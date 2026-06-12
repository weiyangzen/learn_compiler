# Research: sources/linux/tools/testing/selftests/powerpc/primitives/linux/wordpart.h

## Purpose
Provides a local compatibility or macro header used by PowerPC primitive selftests to reuse kernel-style assembly/C helpers in userspace.

## Important APIs/Data Structures
- Important macros/constants: `upper_32_bits`, `lower_32_bits`, `upper_16_bits`, `lower_16_bits`, `REPEAT_BYTE`, `REPEAT_BYTE_U32`, `aligned_byte_mask`.

## Control Flow
Header or assembly control flow is macro/inline driven: callers expand register-save, feature-fixup, byte-mask, or zero-detection helpers at compile time.

## Dependencies
- No external runtime dependency is declared in this file beyond being includable by the surrounding selftest build.

## Integration Points
- The file belongs to the primitives selftest area and supports or builds low-level memory/string primitive tests isolated from the full kernel tree.

## Risks
- Primary risk is silent drift between copied selftest helper definitions and the kernel/user ABI assumptions they model.

## Test/Build Signals
- Header build signal is successful inclusion by its companion C/assembly tests without duplicate definitions or missing macros.
