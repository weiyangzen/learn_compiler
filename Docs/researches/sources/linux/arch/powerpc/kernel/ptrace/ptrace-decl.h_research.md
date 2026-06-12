# Research: sources/linux/arch/powerpc/kernel/ptrace/ptrace-decl.h

## Purpose
`ptrace-decl.h` is the shared contract for the split PowerPC ptrace implementation. It centralizes regset identifiers, architecture-dependent constants, and cross-file function declarations.

## Important APIs/Data Structures
- `enum powerpc_regset`: canonical regset indices used by `ptrace-view.c` and `ptrace.c`.
- Macros:
  - `MSR_DEBUGCHANGE`: which MSR bits ptrace may modify.
  - `PT_MAX_PUT_REG`: highest general register slot writable through `ptrace_put_reg()`.
  - `TVSO`, `TFSO`, `TSO`: shorthand for thread-structure offsets used by `BUILD_BUG_ON` layout checks.
- Declarations for all regset accessors across `ptrace-(no)vsx`, `ptrace-altivec`, `ptrace-spe`, `ptrace-tm`, `ptrace-view`, `ptrace-fpu`, and `ptrace-(no)adv`.

## Control Flow
- The header itself has no runtime flow, but it shapes the compiled control flow by deciding which regset enum members exist under which configs.
- Shared prototypes let `ptrace-view.c` assemble uniform regset tables regardless of which backend file the Makefile selected.

## Dependencies
- Includes `<linux/regset.h>`.
- Depends heavily on PowerPC config options such as `CONFIG_ALTIVEC`, `CONFIG_VSX`, `CONFIG_SPE`, `CONFIG_PPC_TRANSACTIONAL_MEM`, `CONFIG_PPC64`, `CONFIG_PPC_BOOK3S_64`, `CONFIG_CHECKPOINT_RESTORE`, and `CONFIG_PPC_MEM_KEYS`.

## Integration Points
- This is the ABI map between the ptrace frontend files and the feature-specific backend files.
- Regset order here must match the arrays built in `ptrace-view.c`.

## Risks
- Enum-order drift would break regset lookup because callers use constants like `REGSET_FPR` and `REGSET_TM_CGPR`.
- A mismatch between selected backend objects and declared prototypes would surface as link errors or, worse, silent ABI inconsistencies.

## Test/Build Signals
- Build-time config gating is the main signal: only declarations relevant to the selected feature set are visible.
- Downstream `BUILD_BUG_ON` checks in `ptrace-view.c` and `ptrace-tm.c` depend on these macros and shared layout assumptions.
