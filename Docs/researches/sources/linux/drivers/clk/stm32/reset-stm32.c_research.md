# Research: sources/linux/drivers/clk/stm32/reset-stm32.c

## Purpose
This file implements the shared STM32 reset-controller backend used by the RCC clock drivers. It adapts RCC reset bits into the Linux reset-controller framework, supporting both explicit reset-line tables and a generic bank/bit mapping fallback.

## Important APIs/data structures
- Private `struct stm32_reset_data`: holds the spinlock, `reset_controller_dev`, mapped RCC base, clear-register offset, and optional per-id reset-line table.
- `stm32_get_reset_line(...)`: resolves a reset id either through `reset_lines[id]` or by deriving bank/bit positions from the id.
- `stm32_reset_update(...)`: core assert/deassert implementation handling set/clear style registers or read-modify-write style registers.
- `stm32_reset_assert`, `stm32_reset_deassert`, `stm32_reset_status`: reset-controller callbacks.
- `stm32_rcc_reset_init(...)`: allocates the controller state, fills `reset_controller_dev`, and registers it with the reset framework.
- `stm32_reset_ops`: the exported callback table bound into `reset_controller_dev`.

## Control flow
SoC RCC drivers call `stm32_rcc_reset_init` during probe, passing MMIO base plus `clk_stm32_reset_data`. The function allocates `stm32_reset_data`, initializes the spinlock, stores the base and clear-register offset, points the reset controller at the shared ops, sets `nr_resets`, and registers the controller.

At runtime, assert/deassert requests enter `stm32_reset_update`. It first resolves the line metadata. If the SoC supplied an explicit `reset_lines[]` table, that table defines offset, bit, and whether the register uses separate set/clear addresses. If not, the id is decomposed into a 32-bit bank index and bit offset, and `set_clr` is inferred from whether the controller has a nonzero `clear_offset`.

For set/clear style registers, the code writes a single bit either to the base register (assert) or to `base + clear_offset` (deassert). For plain registers, it performs a locked read-modify-write on the target register. Status reads simply sample the configured bit from the register.

## Dependencies
- Linux reset framework via `<linux/reset-controller.h>`.
- MMIO `readl`/`writel`, spinlocks, and device-tree node access.
- Input contract `struct clk_stm32_reset_data` from `reset-stm32.h`.

## Integration points
- Called by `clk-stm32-core.c` and the standalone MP1 driver to publish an RCC-backed reset controller.
- Consumed indirectly by all peripherals whose reset phandles target these STM32 RCC nodes.
- Supports both old-style implicit reset numbering and newer SoC-specific explicit reset tables used by MP21/MP25.

## Risks
- `stm32_get_reset_line` does not bounds-check ids when `reset_lines` is non-NULL; correctness relies on `rcdev.nr_resets` and caller discipline.
- The controller state is allocated with `kzalloc_obj` and registered with `reset_controller_register` rather than a devm helper, so lifetime depends on registration semantics and there is no explicit unregister/free path in this file.
- Fallback bank/bit decoding assumes 32-bit reset banks; a divergent hardware layout would require explicit line tables.

## Test/build signals
- Compile-time validation is straightforward because the file has a narrow API surface and is included by the RCC drivers in this subset.
- Runtime signals come from successful reset-controller registration during RCC probe and from downstream drivers asserting/deasserting peripheral resets.
- Explicit-table users like MP21 and MP25 exercise the per-line metadata path; MP1 exercises the fallback bank/bit mapping path.
