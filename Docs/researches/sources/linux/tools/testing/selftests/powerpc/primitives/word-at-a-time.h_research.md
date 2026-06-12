# Research: sources/linux/tools/testing/selftests/powerpc/primitives/word-at-a-time.h

## Purpose
Provides PowerPC word-at-a-time zero-byte detection and load_unaligned_zeropad primitives for endian and word-size variants.

## Important APIs/Data Structures
- Data structures/types referenced or defined: `struct word_at_a_time`.
- Important functions/entry points: `prep_zero_mask()`, `find_zero()`, `has_zero()`, `zero_bytemask()`, `create_zero_mask()`, `count_masked_bytes()`, `load_unaligned_zeropad()`.
- Important macros/constants: `WORD_AT_A_TIME_CONSTANTS`, `create_zero_mask`, `zero_bytemask`, `FIXUP_SECTION`.

## Control Flow
Header or assembly control flow is macro/inline driven: callers expand register-save, feature-fixup, byte-mask, or zero-detection helpers at compile time.

## Dependencies
- Direct includes: `<linux/bitops.h>`, `<linux/wordpart.h>`, `<asm/asm-compat.h>`, `<asm/extable.h>`.
- Depends on PowerPC assembler syntax and local copied kernel assembly macros.

## Integration Points
- The file belongs to the primitives selftest area and supports or builds low-level memory/string primitive tests isolated from the full kernel tree.

## Risks
- Primary risk is silent drift between copied selftest helper definitions and the kernel/user ABI assumptions they model.

## Test/Build Signals
- Header build signal is successful inclusion by its companion C/assembly tests without duplicate definitions or missing macros.
