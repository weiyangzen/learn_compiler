# Research: sources/linux/arch/powerpc/kernel/cpu_setup_ppc970.S

## Purpose
Implements assembly-level preinit, setup, and restore sequences for PPC970-family CPUs, mainly around HID register programming, interrupt prefix setup, and hypervisor-mode handling.

## Important APIs/data structures
- `__cpu_preinit_ppc970`: clears problematic HID4/HID5 bits before MMU-off transitions and enables basic HID1 behaviors.
- `__setup_cpu_ppc970` and `__setup_cpu_ppc970MP`: program HID0 low-power mode bits and save HID state.
- `__restore_cpu_ppc970`: restores saved HID0/HID1/HID4/HID5 state from `cpu_state_storage`.
- Static save area `cpu_state_storage` with slots `CS_HID0..CS_HID5`.

## Control flow
- Each entry first checks `MSR_HV`; non-HV execution jumps to logic that clears `CPU_FTR_HVMODE` in the passed `cpu_spec`.
- Preinit normalizes HID4/HID5 and HID1, then clears `HIOR`.
- Setup paths program HID0 differently for 970 vs 970MP, set `LPES1` in HID4, save the resulting HID state, and detect Apple/non-HV style execution by re-reading HID4.
- Restore replays the saved HID values with required `sync/isync` barriers.

## Dependencies
- Uses processor/SPRN definitions from `<asm/processor.h>`, `<asm/cputable.h>`, and `<asm/ppc_asm.h>`.
- Layout assumptions depend on `CPU_SPEC_FEATURES` offset from `<asm/asm-offsets.h>`.

## Integration points
- Referenced by PPC970 entries in `cpu_specs_book3s_64.h`.
- Cooperates with `cputable.c` through the passed `struct cpu_spec *` to disable HV-related features when unsupported.

## Risks
- HID programming is timing/order sensitive; missing barriers can leave stale machine state.
- The file uses a single static storage block, so its design assumes per-CPU sequencing managed by higher-level bringup/restore code.
- The non-HV path writes directly into `cpu_spec` fields using fixed offsets, which is fragile against struct layout changes.

## Test/build signals
- Build signal is correct assembly symbol export and linkage from 64-bit Book3S cpu tables.
- Runtime signals include working interrupt prefix behavior, proper nap/deepnap setup, and successful CPU state restore across suspend/hotplug paths.
