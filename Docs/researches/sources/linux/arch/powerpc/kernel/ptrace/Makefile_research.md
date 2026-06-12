# Research: sources/linux/arch/powerpc/kernel/ptrace/Makefile

## Purpose
This Makefile composes the PowerPC ptrace implementation from a base layer plus optional regset and debug backends selected by Kconfig.

## Important APIs/Data Structures
- `obj-y += ptrace.o ptrace-view.o ptrace-fpu.o`: unconditional core pieces.
- Conditional objects:
  - `ptrace32.o` under `CONFIG_COMPAT`
  - `ptrace-vsx.o` under `CONFIG_VSX`, otherwise `ptrace-novsx.o`
  - `ptrace-altivec.o` under `CONFIG_ALTIVEC`
  - `ptrace-spe.o` under `CONFIG_SPE`
  - `ptrace-tm.o` under `CONFIG_PPC_TRANSACTIONAL_MEM`
  - `ptrace-adv.o` under `CONFIG_PPC_ADV_DEBUG_REGS`, otherwise `ptrace-noadv.o`
- `CFLAGS_ptrace-view.o += -DUTS_MACHINE='"$(UTS_MACHINE)"'`: injects the machine name into the regset view definition.

## Control Flow
- Kbuild selects exactly one VSX backend and exactly one hardware-debug backend.
- Optional feature objects extend the regset inventory that `ptrace-view.c` exposes and that `ptrace.c` dispatches.

## Dependencies
- Tightly coupled to the symbol declarations in `ptrace-decl.h`.
- Depends on PowerPC Kconfig options to match the expectations compiled into `ptrace.c`, `ptrace-view.c`, and the various regset helpers.

## Integration Points
- This file is the integration map for the ptrace subsystem directory.
- It ensures the ABI-facing frontends always link against a backend implementation for FPR access, debug stepping, and optional register classes.

## Risks
- Misconfigured object selection would lead to unresolved symbols or an ABI missing expected regsets.
- The fallback objects (`ptrace-novsx.o`, `ptrace-noadv.o`) are important because the shared core expects the same function names regardless of feature presence.

## Test/Build Signals
- Build success is the main signal: the Makefile guarantees one-provider-per-symbol selection.
- The explicit `UTS_MACHINE` define is also a correctness signal because `user_ppc_native_view` exports that name to ptrace/ELF consumers.
