# Research: sources/linux/tools/power/cpupower/utils/idle_monitor/amd_fam14h_idle.c

## Purpose
This x86-only idle monitor provides AMD family 12h/14h package C-state and northbridge P1 counters through PCI configuration registers.

## Important APIs/Data Structures
The monitor is `amd_fam14h_monitor`. It exposes cstates `!PC0`, `PC1`, `PC6`, and `NBP1` in `amd_fam14h_cstates`. State is stored in `previous_count` and `current_count` arrays, `amd_fam14h_pci_dev`, `pci_acc`, `nbp1_entered`, and measurement timing variables.

## Control Flow
Registration checks AMD vendor and family 0x12 or 0x14, names the monitor, allocates per-CPU counter arrays, opens PCI slot 0x18 function 6, and disables NBP1 state if capability is absent. Start enables PCI counters and clears previous values. Stop reads counters, disables them, records elapsed time, and warns on overflow risk. Count callbacks convert 80 ns tick deltas into percentages or expose NBP1 as a boolean.

## Dependencies
It depends on x86 compilation, libpci, cpupower CPU vendor/family data, PCI helper lookup, monitor framework types, `timespec_diff_us`, and root access.

## Integration Points
`idle_monitors.def` includes `DEF(amd_fam14h)`, so `cpupower-monitor.c` attempts to register it. Results are printed through the generic monitor table formatting.

## Risks
PCI device and register offsets are family-specific. Counter arrays are allocated before PCI lookup and are not freed if registration later returns null. Per-CPU loops use package-wide PCI counters, so semantics can be confusing on multi-core systems. Overflow warning is based on a fixed tick rate.

## Test/Build Signals
Build requires x86 and libpci. Runtime testing needs AMD family 12h/14h hardware and root access. Verify monitor listing, interval output, overflow warning threshold behavior, NBP1 capability gating, and graceful absence on nonmatching CPUs.
