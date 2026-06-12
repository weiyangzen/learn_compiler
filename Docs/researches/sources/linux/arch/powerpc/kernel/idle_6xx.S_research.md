# Research: sources/linux/arch/powerpc/kernel/idle_6xx.S

## Purpose
This file implements assembly idle support for 6xx/7xxx-class 32-bit PowerPC CPUs, including early per-CPU idle-state initialization, NAP/DOZE entry, and wakeup register restoration for processors with CPU-specific power-management quirks.

## Important APIs/data structures
- Initialization hook: `init_idle_6xx`.
- Main idle entry: `ppc6xx_idle`.
- Wakeup fixup: `power_save_ppc32_restore`.
- Per-CPU saved register arrays: `nap_save_msscr0`, `nap_save_hid1`.
- Runtime policy variable: `powersave_lowspeed`.
- Feature-based fixup usage: `CPU_FTR_CAN_NAP`, `CPU_FTR_CAN_DOZE`, `CPU_FTR_NAP_DISABLE_L2_PR`, `CPU_FTR_DUAL_PLL_750FX`, `CPU_FTR_ALTIVEC`.

## Control flow
- `init_idle_6xx` clears stale NAP bits from HID0 and snapshots CPU-specific state such as `MSSCR0` and `HID1` into per-CPU arrays for later restore.
- `ppc6xx_idle` determines the best allowed low-power mode by checking static CPU features plus runtime `powersave_nap`.
- Before entering NAP it may disable problematic L2 prefetch, force cache activity to quiesce, or switch 750FX PLL speed.
- It then programs HID0, sets `_TLF_NAPPING` in thread flags, enables `MSR_EE|MSR_POW`, and spins until a wakeup exception returns through the idle fixup path.
- `power_save_ppc32_restore` rewrites the interrupted frame so return goes back through LR, restores saved CPU-specific registers after wake, and preserves `r10`.

## Dependencies
- CPU feature fixups from `asm/feature-fixups.h`.
- Thread/local flag offsets from `asm/thread_info.h`.
- Global variables from C-side idle policy such as `powersave_nap`.

## Integration points
- Called during early CPU setup from startup assembly.
- Used as a concrete `power_save` implementation for supported processors.
- Cooperates with exception-return code via `_TLF_NAPPING` and by patching the saved NIP.

## Risks
- Several CPU workarounds are feature-conditional and hardware-quirk specific.
- Idle entry assumes exception return paths will notice `_TLF_NAPPING` and route back correctly.
- Register restore paths are assembly-only and easy to break with frame-layout changes.

## Test/build signals
- Build/runtime behavior depends heavily on CPU feature fixups and configs such as `CONFIG_SMP`.
- Successful idle wakeups on 6xx/7xxx/750FX-like systems are the main signal.
- No direct tests exist in the file.
