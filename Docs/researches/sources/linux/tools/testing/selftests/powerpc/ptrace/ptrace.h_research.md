# Research: sources/linux/tools/testing/selftests/powerpc/ptrace/ptrace.h

## Purpose
Provides shared ptrace helper routines for PowerPC selftests, including attach/detach flow and live/checkpointed register set access. This file has 809 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `start_trace`, `stop_trace`, `cont_trace`, `ptrace_read_regs`, `ptrace_write_regs`, `show_tar_registers`, `write_tar_registers`, `show_tm_checkpointed_state`, `write_ckpt_tar_registers`, `show_fpr`, `write_fpr`, `show_ckpt_fpr`, `write_ckpt_fpr`, `show_gpr`, `sys_ptrace`, `poke_fprs`, `write_gpr`, `show_ckpt_gpr`. Data structures: `fpr_regs`, `tm_spr_regs`, `iovec`, `iovec`, `iovec`, `iovec`, `iovec`, `iovec`. Key macros/constants: `__SANE_USERSPACE_TYPES__`, `TEST_PASS`, `TEST_FAIL`, `NT_PPC_TAR`, `NT_PPC_PPR`, `NT_PPC_DSCR`, `NT_PPC_EBB`, `NT_PPC_PMU`, `NT_PPC_TM_CGPR`, `NT_PPC_TM_CFPR`, `NT_PPC_TM_CVMX`, `NT_PPC_TM_CVSX`, `NT_PPC_TM_SPR`, `NT_PPC_TM_CTAR`.

## Control Flow
The header has no standalone runtime path. Callers include it to obtain constants, prototypes, inline helpers, or validation routines that are executed from neighboring tests.

## Dependencies
Explicit includes/imports: `inttypes.h`, `unistd.h`, `stdlib.h`, `string.h`, `malloc.h`, `errno.h`, `time.h`, `sys/ptrace.h`, `sys/ioctl.h`, `sys/uio.h`, `sys/types.h`, `sys/wait.h`. Additional dependencies: PowerPC ptrace regsets and the local `utils`/register helper layer.

## Integration Points
Integrates with the PowerPC kselftest ptrace suite, kernel ptrace regset implementations, and child/parent synchronization patterns used to observe live or checkpointed register state.

## Risks
ptrace behavior is sensitive to exact stop state, regset sizes, and PowerPC kernel feature support; HTM availability varies by processor, compatibility mode, and synthetic TM behavior.

## Test/Build Signals
Build success of including tests is the primary signal; there is no standalone binary for this header. TM abort causes and `TEXASR`/`tcheck` state are important runtime signals.
