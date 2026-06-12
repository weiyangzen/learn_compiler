# Research: sources/linux/tools/testing/selftests/powerpc/primitives/asm/asm-compat.h

## Purpose
Provides a local compatibility or macro header used by PowerPC primitive selftests to reuse kernel-style assembly/C helpers in userspace.

## Important APIs/Data Structures
- Important macros/constants: `PPC_LL`, `PPC_STL`, `PPC_STLU`, `PPC_LCMPI`, `PPC_LCMPLI`, `PPC_LCMP`, `PPC_LONG`, `PPC_LONG_ALIGN`, `PPC_TLNEI`, `PPC_LLARX`, `PPC_STLCX`, `PPC_CNTLZL`, and other local constants.

## Control Flow
Header or assembly control flow is macro/inline driven: callers expand register-save, feature-fixup, byte-mask, or zero-detection helpers at compile time.

## Dependencies
- Direct includes: `<asm/asm-const.h>`, `<asm/types.h>`, `<asm/ppc-opcode.h>`.
- Depends on PowerPC assembler syntax and local copied kernel assembly macros.

## Integration Points
- The file belongs to the primitives selftest area and supports or builds low-level memory/string primitive tests isolated from the full kernel tree.

## Risks
- Primary risk is silent drift between copied selftest helper definitions and the kernel/user ABI assumptions they model.

## Test/Build Signals
- Header build signal is successful inclusion by its companion C/assembly tests without duplicate definitions or missing macros.
