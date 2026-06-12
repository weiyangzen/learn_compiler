# Research: sources/linux/arch/arm64/kernel/smp_spin_table.c

## Purpose
- Implements the arm64 `"spin-table"` secondary CPU boot protocol.
- Handles the firmware contract where secondaries poll a release address and a holding pen value.

## Important APIs/Data Structures
- `secondary_holding_pen_release` is the MMU-off visible release token polled by secondaries.
- `cpu_release_addr[]` stores the per-CPU firmware-provided `cpu-release-addr`.
- `smp_spin_table_ops` publishes `.cpu_init`, `.cpu_prepare`, and `.cpu_boot` callbacks as a `struct cpu_operations`.

## Control Flow
- `smp_spin_table_cpu_init` reads the `cpu-release-addr` property from the CPU DT node.
- `smp_spin_table_cpu_prepare` maps that release address, writes the physical address of `secondary_holding_pen`, flushes it to PoC, then sends `sev()`.
- `smp_spin_table_cpu_boot` writes the target CPU's MPIDR-derived release value into `secondary_holding_pen_release`, flushes it, and sends `sev()` again.

## Dependencies
- Depends on DT CPU nodes, cache maintenance helpers, `ioremap_cache`, and `secondary_holding_pen` defined elsewhere in the arm64 boot path.
- Uses the generic `cpu_operations` interface consumed by `smp.c`.

## Integration Points
- Selected as the per-CPU boot backend when firmware advertises `"spin-table"` as the enable method.
- Interacts with bootloader or firmware code that polls the release address and jumps into the arm64 secondary holding pen.

## Risks
- Visibility rules are explicit: missing cache clean/invalidate would break bring-up on non-coherent observers.
- The protocol hardcodes little-endian release-address writing per the boot ABI; firmware that ignores that requirement will fail.
- `cpu_release_addr` absent or wrong in DT leads to secondary CPUs never leaving firmware spin loops.

## Test/Build Signals
- Error logs on missing `cpu-release-addr` give clear bring-up diagnostics.
- The `.mmuoff.data.read` placement of `secondary_holding_pen_release` signals linker/layout sensitivity for early boot code.
- The file is self-contained around `smp_spin_table_ops`, making backend selection easy to trace in boot logs.
