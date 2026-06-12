# Research: sources/linux/arch/powerpc/include/asm/perf_event.h

## Purpose
Provides the PowerPC perf-event facade that selects server/classic PMU support, optionally layers in Freescale embedded PMUs, and defines perf-register collection helpers.

## Important APIs/data structures
- Includes `asm/perf_event_server.h` when `CONFIG_PPC_PERF_CTRS` is enabled and `asm/perf_event_fsl_emb.h` when `CONFIG_FSL_EMB_PERF_EVENT` is enabled.
- `perf_arch_bpf_user_pt_regs()` and `perf_arch_fetch_caller_regs()` adapt PowerPC pt_regs layout for perf/BPF.
- `is_sier_available()`, `get_pmcs_ext_regs()`, and `PERF_REG_EXTENDED_MASK` expose extended PMU-register capability.

## Control flow
Compile-time selection chooses which backend headers participate. At runtime, perf uses the caller-reg helper to seed pt_regs snapshots and consults the extended-register helpers when PMU support exists.

## Dependencies
Depends on ptrace/register definitions and on one or both PMU backend headers.

## Integration points
Used by the perf core, BPF perf-reg collection, and architecture-specific PMU drivers.

## Risks
This header hides multiple backend combinations behind one facade. Mis-gating PMU support can leave perf code with inconsistent helpers or register masks.

## Test/build signals
Signals include builds with server PMUs, Freescale embedded PMUs, and generic perf events, plus runtime sampling that reads caller regs and extended PMU state.
