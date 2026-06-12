# Research: sources/linux/arch/x86/kernel/reboot_fixups_32.c

## Purpose
- Provides 32-bit board-specific reboot fixups for a small set of legacy chipsets whose normal reboot mechanisms are unreliable.

## Important APIs/Data Structures
- Per-device reset helpers: `cs5530a_warm_reset()`, `cs5536_warm_reset()`, `rdc321x_reset()`, `ce4100_reset()`.
- `struct device_fixup` and `fixups_table[]`: static mapping from PCI ids to the reset helper to try.
- `mach_reboot_fixups()`: weakly linked reboot hook implementation consumed by `reboot.c`.

## Control Flow
- `mach_reboot_fixups()` returns immediately if called from interrupt context, because PCI walking is not safe there.
- Otherwise it scans the fixup table, probes for matching PCI devices, and invokes the reset helper for each present match.
- Each helper pokes device-specific config/MSR/port state to trigger a warm or hard reset and generally expects not to return.

## Dependencies
- Depends on PCI enumeration, low-level delay and I/O/MSR helpers, and the weak reboot-fixup contract used by `reboot.c`.

## Integration Points
- Invoked from the keyboard-controller reboot path before falling through to more generic reboot mechanisms.

## Risks
- Device-specific reset sequences are brittle and only lightly abstracted; incorrect matches or changed silicon behavior could hang the reboot path.
- Because this is a fallback/emergency context, there is little error recovery beyond continuing to the generic path.

## Test/Build Signals
- Runtime validation is simply whether affected hardware reboots successfully via the standard reboot path.
- The file’s usefulness is bounded to `CONFIG_X86_32` style environments and legacy boards listed in `fixups_table`.

