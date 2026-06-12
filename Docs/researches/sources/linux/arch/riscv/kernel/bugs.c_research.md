# Research: sources/linux/arch/riscv/kernel/bugs.c

## Purpose
Tracks and exposes mitigation state for the RISC-V Ghostwrite issue tied to the T-Head vector extension. It decides whether to disable `xtheadvector` during boot-time alternative patching.

## Important APIs/Data Structures
- `ghostwrite_set_vulnerable()`, `ghostwrite_enable_mitigation()`, `ghostwrite_get_state()`.
- `cpu_show_ghostwrite()` formats the user-visible CPU vulnerability string.
- `ghostwrite_state` uses `enum mitigation_state`.
- `disable_xtheadvector()` and `cpu_mitigations_off()` drive the mitigation decision.

## Control Flow
Detection code elsewhere marks the CPU vulnerable through `ghostwrite_set_vulnerable()`. Before alternative patching, `ghostwrite_enable_mitigation()` checks config support, current state, and global mitigation policy; if all match, it disables the vendor extension and flips state to `MITIGATED`. Sysfs-style reporting then converts the state into text.

## Dependencies
Relies on generic CPU/device formatting support plus `asm/bugs.h` and `asm/vendor_extensions/thead.h`.

## Integration Points
Feeds architecture vulnerability reporting and must run early enough that alternative patching sees the final extension state. It also affects any code that keys behavior on T-Head vector availability.

## Risks
- Ordering is critical: calling mitigation too late means alternatives may already have been patched for the vulnerable extension state.
- The file assumes the issue matters only when `CONFIG_RISCV_ISA_XTHEADVECTOR` is enabled.

## Test/Build Signals
- Build signal is the `CONFIG_RISCV_ISA_XTHEADVECTOR` gate.
- Runtime signals are the returned mitigation boolean and the string emitted by `cpu_show_ghostwrite()`.
