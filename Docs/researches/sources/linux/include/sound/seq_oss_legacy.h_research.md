# Research: sources/linux/include/sound/seq_oss_legacy.h

## Purpose
This small header provides legacy OSS sequencer macro compatibility, currently ensuring `SAMPLE_TYPE_AWE32` is available when older soundcard definitions do not provide it.

## Important APIs and Data Structures
The only local definition is `SAMPLE_TYPE_AWE32` with value `0x20`, guarded by `#ifndef`. The header includes `<linux/soundcard.h>` for the broader OSS compatibility definitions.

## Control Flow
There is no runtime control flow. The preprocessor imports OSS soundcard definitions and supplies the missing sample type macro only when necessary.

## Dependencies
The header depends on Linux OSS soundcard compatibility declarations. It is intended for code that still needs AWE32 sample type constants while compiling against varying OSS header versions.

## Integration Points
It supplements `seq_oss.h` users and legacy OSS synth code paths that reference AWE32 sample patch formats.

## Risks
The macro is compatibility-only; adding more legacy constants here could hide mismatches with the real OSS UAPI. Code must not treat this header as a full replacement for `<linux/soundcard.h>`.

## Test and Build Signals
Build-only coverage is the main signal. Useful checks include compiling OSS sequencer legacy code both when `SAMPLE_TYPE_AWE32` is already defined by the included header and when this fallback provides it.
