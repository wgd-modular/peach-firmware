# Banana

Hagiwo's chord oscillator, the firmware of WGD Modular's Banana module. Four voices play one of nine chords in one of eight voicings, spread over up to about three octaves, and a fifth voice can add the root as a bass note below them. All voices play the same wave, one of eight. It plays all the time, there is no envelope.

## Controls

| Input | Pin | Function |
|---|---|---|
| 1 V/Oct CV | A5 | pitch |
| Frequency pot | A1 | coarse pitch, from C1 (32.7 Hz) fully left to about F#3 (185 Hz) fully right, at 0 V |
| Detune pot | A2 | inversion, 16 steps: 8 without and 8 with bass |
| OSC 2 Level pot + CV | A3 | chord, 9 steps |
| Wave button | D8 | next wave, saved in EEPROM |
| Out | A0 (DAC) | all five voices |

Turning the Detune pot right goes through the inversions and then spreads them wider. Past the middle the bass comes in, an octave below the root, and the same voicings come back in reverse order. A CV into OSC 2 Level steps through the chords.

## Chords

OSC 2 Level from left to right, with the notes of the four voices in semitones above the root:

| Chord | Notes |
|---|---|
| Major | 0, 4, 7, 12 |
| Major 7th | 0, 4, 7, 11 |
| Major add 9 | 0, 4, 7, 14 |
| Sus2 | 0, 2, 7, 12 |
| Minor add 9 | 0, 3, 7, 14 |
| Minor 7th | 0, 3, 7, 10 |
| Minor | 0, 3, 7, 12 |
| Root and 5th | 0, 7, 7, 12 |
| Root only | 0, 0, 0, 0 |

With Root only the inversions stack the root in octaves.

## Inversions

The steps of the Detune pot from left to right, with the notes of a C major chord. Each ' is an octave up:

| Without bass | With bass | Notes | Voicing |
|---|---|---|---|
| 1 | 16 | C G E' C'' | root position over two octaves |
| 2 | 15 | E C' G' C'' | 1st inversion |
| 3 | 14 | G C' E' C'' | 2nd inversion |
| 4 | 13 | C' E' G' C'' | close, chords with a 7th or 9th have it as the lowest note |
| 5 | 12 | C G' E'' C''' | root position over three octaves |
| 6 | 11 | E G' C'' C''' | 1st inversion, wide |
| 7 | 10 | G C' E'' C''' | 2nd inversion, wide |
| 8 | 9 | C' G' C'' E''' | like step 4, spread wide |

The bass plays the C an octave below the lowest one in the table. With the Frequency pot fully left at 0 V that is 16 Hz, too low to hear well, so tune the module up a bit to use it.

## Waves

The Wave button steps through the waves and wraps around after the last one. The wave is saved, so the module starts with the one it was switched off with.

| # | Wave |
|---|---|
| 1 | Saw |
| 2 | Square |
| 3 | Triangle with rounded corners |
| 4 | Sine |
| 5 | Chebyshev, a saw bent by the third Chebyshev polynomial |
| 6 | Half sine that wraps around at the top of its range |
| 7 | Sigmoid, a saw with soft corners |
| 8 | Ramp, a saw in 256 steps, which sounds close to the saw |

## Coming from Banana

The Banana module has a CV input for the chord and one for the inversion. On Peach the OSC 2 Level CV moves the chord, the inversion only has its pot. Banana's inversions start from a close chord and move the voices up an octave one after the other, with the bass on the root. Here they are open voicings and the bass is an octave lower. The Root and 5th chord is new too. Banana's frequency knob goes from 0 to 255 Hz, here the Frequency pot goes from C1 to about F#3 and the CV adds to that. To change the wave Banana has you turn the inversion knob fully right and pick it with the chord knob, here the Wave button steps through the waves.

Banana rounds each voice down to whole hertz, which puts chords around C1 up to about half a semitone out of tune and lower ones further still. With a high CV, from about 2.4 V in the middle inversions where the voices sit highest and from about 3.8 V in the outer ones, it reads past the end of its pitch table and plays wrong notes. It also plays each voice with only eight levels at 16 kHz, which sounds gritty. Here every voice is in tune across the whole range and plays at 40 kHz in full resolution. Voices that land on the same note, as with Root only, play as one note at the loudness they have on average, instead of adding up or cancelling out depending on how their phases line up. The waves are smoothed where they jump, and between 4.2 and 6.7 kHz a voice turns into a sine, so high notes do not fold back as off-key tones. Only the half sine, the brightest of the waves, still folds back on high chords.

## Build & upload

From the repo root:

```bash
pixi run build banana
```

This places the firmware in `src/banana/build/banana.ino.bin`. See the [main README](../../README.md) for building in the Arduino IDE instead.

## Author

Hagiwo, from his [chord VCO](https://note.com/solder_state/n/n681d2e07e324), which WGD Modular's Banana module runs.
