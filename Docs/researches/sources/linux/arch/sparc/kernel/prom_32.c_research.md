# Research: sources/linux/arch/sparc/kernel/prom_32.c

## Purpose
This file implements SPARC32-specific PROM/Open Firmware helpers for early allocation, device-path component construction, console discovery, and a small amount of architecture glue for OF population.

## Important APIs/Data Structures
- `prom_early_alloc()`: memblock-backed early allocator used while building the PROM-derived device tree.
- Path builders: `build_path_component()` plus bus-specific helpers for generic SPARC32, SBUS, PCI, EBUS, and AMBA/AMBAPP nodes.
- Console initialization: `of_console_init()`.
- Stubbed architecture hooks: `of_fill_in_cpu_data()` and `irq_trans_init()`.

## Control Flow
`prom_early_alloc()` allocates aligned memory via `memblock_alloc_or_panic()` and increments `prom_early_allocated`. Path building walks parent bus type to decide how to format node names such as `name@slot,offset` or `name@dev,func`, then allocates a persistent copy of the formatted string. `of_console_init()` branches heavily on PROM version. For PROM V0 it interprets `pv_stdout` as screen or serial and walks nodes by type. For PROM V2/V3 it resolves the stdout instance to a package handle via PROM callbacks, validates the resulting device node type, and derives the final `of_console_path` either from the node path or from the root `stdout-path` property. In all cases it sets `of_console_device`, extracts `of_console_options`, and logs the final stdout device path. CPU-data population and IRQ translation are explicitly no-ops on this side.

## Dependencies
- PROM firmware interfaces from `asm/oplib.h` and the legacy `romvec`.
- OF helpers such as `of_find_property()`, `of_find_node_by_phandle()`, and node-type iteration macros.
- LEON/AMBA-specific register structures for path encoding.
- Shared declarations from `prom.h`.

## Integration Points
`prom_common.c` calls `build_path_component()` indirectly during OF PDT tree construction and always calls `of_console_init()` after the tree is built. Boot setup in `setup_32.c` relies on PROM console behavior being correct early in boot. The empty `irq_trans_init()` and `of_fill_in_cpu_data()` make it clear that 32-bit builds do not use the richer 64-bit OF IRQ/cpu topology machinery from sibling files.

## Risks
The code is tightly coupled to legacy PROM version behavior and to exact property layouts such as `reg`, `stdout-path`, and legacy `pv_stdout` semantics. The console path logic hard-fails with `prom_halt()` on missing or inconsistent firmware data, so malformed firmware prevents boot rather than degrading gracefully.

## Test/Build Signals
There are no unit tests. Boot-time signals include the `OF stdout device is:` log line and the ability to proceed past PROM device-tree construction. The two empty exported init hooks are also a build signal that 32-bit configuration intentionally omits the more advanced 64-bit PROM IRQ and CPU enumeration paths.
