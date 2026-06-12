# Research: sources/linux/tools/testing/selftests/powerpc/primitives/asm/ppc_asm.h

## Purpose
Provides a local compatibility or macro header used by PowerPC primitive selftests to reuse kernel-style assembly/C helpers in userspace.

## Important APIs/Data Structures
- Important functions/entry points: `name()`.
- Important macros/constants: `SZL`, `SAVE_GPRS`, `REST_GPRS`, `SAVE_NVGPRS`, `REST_NVGPRS`, `ZEROIZE_GPRS`, `ZEROIZE_NVGPRS`, `ZEROIZE_GPR`, `SAVE_GPR`, `REST_GPR`, `SANITIZE_SYSCALL_GPRS`, `SANITIZE_GPR`, and other local constants.
- Reads or writes PowerPC SPRs through `mfspr()`/`mtspr()` for MMCR, PMC, BESCR, EBB, or PVR state.

## Control Flow
Header or assembly control flow is macro/inline driven: callers expand register-save, feature-fixup, byte-mask, or zero-detection helpers at compile time.

## Dependencies
- Direct includes: `<linux/stringify.h>`, `<asm/asm-compat.h>`, `<asm/processor.h>`, `<asm/ppc-opcode.h>`, `<asm/firmware.h>`, `<asm/feature-fixups.h>`, `<asm/extable.h>`.
- Depends on PowerPC assembler syntax and local copied kernel assembly macros.

## Integration Points
- The file belongs to the primitives selftest area and supports or builds low-level memory/string primitive tests isolated from the full kernel tree.

## Risks
- Primary risk is silent drift between copied selftest helper definitions and the kernel/user ABI assumptions they model.

## Test/Build Signals
- Header build signal is successful inclusion by its companion C/assembly tests without duplicate definitions or missing macros.
