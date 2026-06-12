# Research: sources/linux/sound/hda/core/array.c

## Purpose
This file provides a small dynamically growing array helper used by HD-audio code for variable-length codec data such as hints, verbs, and pin configurations.

## Important APIs/Data Structures
- `snd_array_new()` returns a zeroed slot for a new element, growing the backing allocation as needed.
- `snd_array_free()` releases the backing allocation and resets counters.
- The functions operate on `struct snd_array`, whose fields include `elem_size`, `alloc_align`, `used`, `alloced`, and `list`.

## Control Flow
`snd_array_new()` validates that `elem_size` is set, checks whether `used` has reached `alloced`, grows by `alloc_align` elements with `krealloc()` when necessary, zeroes the newly allocated region, updates `alloced`, and returns the next element while incrementing `used`. `snd_array_free()` frees `list` and resets the array to an empty state.

## Dependencies
The file depends on kernel memory allocation helpers and ALSA/HDA definitions from `<sound/core.h>` and `<sound/hdaudio.h>`. It assumes callers initialized the `struct snd_array` metadata before adding elements.

## Integration Points
The common codec sysfs code uses this helper for init verbs, hints, and user pin configs. Other HDA codec/core code can use the exported symbols to maintain compact dynamically sized arrays without open-coding allocation growth.

## Risks
The helper is not internally synchronized; callers must hold the appropriate lock when arrays can be accessed concurrently. The hard `num >= 4096` guard limits allocation growth, so callers must handle NULL for large or malformed input. Pointer arithmetic on the `void *` allocation relies on compiler support used in the kernel.

## Test/Build Signals
Build success requires exported symbols to satisfy HDA users. Runtime signals include successful sysfs hint/pin/verb insertion and clean freeing without leaks. Allocation failure paths should return NULL and leave the previous array intact.
