# Research: sources/linux/include/uapi/linux/patchkey.h

## Purpose
This header defines the legacy `_PATCHKEY` macro used by OSS soundcard patch/key APIs while preventing direct inclusion. It exists for userspace compatibility.

## Important APIs/Data Structures
The only public macro is `_PATCHKEY(id)`, defined differently for big-endian and little-endian userspace. The file requires `_LINUX_PATCHKEY_H_INDIRECT` to be defined before inclusion and emits an error if included directly.

## Control Flow
There is no runtime control flow. The preprocessor includes `<endian.h>` for userspace, detects byte order, and defines `_PATCHKEY(id)` to produce endian-correct patch key values.

## Dependencies
The header depends on indirect inclusion through soundcard headers and on userspace endian macros from `<endian.h>` when not compiling in the kernel.

## Integration Points
It integrates with `<sys/soundcard.h>` or kernel soundcard headers, especially compatibility with older `awe_voice.h` behavior.

## Risks
Direct inclusion intentionally fails. Byte-order macros must be available and recognized, or preprocessing fails. Code should not duplicate `_PATCHKEY` definitions because this header exists to centralize legacy behavior.

## Test/Build Signals
Build tests should include the proper soundcard wrapper rather than this header directly. Direct include should fail by design. Cross-endian builds should verify `_PATCHKEY(id)` expands to the expected layout.
