# Research: sources/linux/drivers/bus/mvebu-mbus.c

## Purpose

This file implements the Marvell EBU MBUS address-window manager used on Kirkwood, Dove, Orion5x, MV78xx0, and Armada families. It initializes SDRAM and CPU-to-device decode windows, exposes helper APIs that other drivers use to discover DRAM topology or allocate decode windows for DMA, parses optional static windows from device tree, and preserves window state across suspend/resume.

## Important APIs/Data Structures

- `struct mvebu_mbus_state` is the central singleton state. It stores remapped register bases, debugfs entries, PCIe aperture resources, SoC-specific callbacks, coherency mode, and saved suspend/resume register snapshots.
- `struct mvebu_mbus_soc_data` abstracts per-SoC layout differences such as window count, remap register placement, SDRAM-window decoding, and suspend save/show callbacks.
- `struct mbus_dram_target_info mvebu_mbus_dram_info` and `mvebu_mbus_dram_info_nooverlap` are exported through `mv_mbus_dram_info()` and `mv_mbus_dram_info_nooverlap()` so downstream DMA-capable drivers can program their own inbound windows correctly.
- Window-manipulation helpers include `mvebu_mbus_read_window()`, `mvebu_mbus_disable_window()`, `mvebu_mbus_window_conflicts()`, `mvebu_mbus_setup_window()`, and `mvebu_mbus_alloc_window()`.
- Exported public APIs are `mvebu_mbus_add_window_remap_by_id()`, `mvebu_mbus_add_window_by_id()`, `mvebu_mbus_del_window()`, `mvebu_mbus_get_pcie_mem_aperture()`, `mvebu_mbus_get_pcie_io_aperture()`, `mvebu_mbus_get_dram_win_info()`, `mvebu_mbus_get_io_win_info()`, and `mvebu_mbus_save_cpu_target()`.

## Control Flow

- Early initialization enters either `mvebu_mbus_init()` for board code or `mvebu_mbus_dt_init()` for DT-based systems. Both select a matching `mvebu_mbus_soc_data` record and then call `mvebu_mbus_common_init()`.
- `mvebu_mbus_common_init()` remaps MBUS, SDRAM, and optional bridge register regions, disables all CPU-device windows, decodes SDRAM chip-select windows through SoC callbacks, computes the no-overlap DRAM view, optionally enables hardware I/O coherency barriers, and registers syscore suspend/resume handlers.
- DT boot additionally runs `mbus_dt_setup()`, which iterates `ranges` entries, extracts target/attribute IDs from the encoded bus address, and pre-installs static decode windows with `mbus_dt_setup_win()`.
- Runtime callers that need a new outbound device window use `mvebu_mbus_add_window_*()`. The code first checks overlap/compatibility with `mvebu_mbus_window_conflicts()`, finds a free slot, and writes the window base/control/remap registers.
- Suspend calls `mvebu_mbus_suspend()` to snapshot each window plus optional MBUS bridge registers. Resume restores the bridge first and then each window in `mvebu_mbus_resume()`.
- Separate `fs_initcall(mvebu_mbus_debugfs_init)` creates `debugfs` files that dump SDRAM and device windows once the global state has been initialized.

## Dependencies

- Kernel MMIO, resource, and init infrastructure: `ioremap()`, `readl()/writel()`, `syscore`, `debugfs`, `memblock`, `of_address`, and `of_range_parser`.
- MBUS-specific public contracts from `<linux/mbus.h>` supply `struct mbus_dram_target_info` and the exported helper API used by Marvell peripheral drivers.
- Device tree integration depends on `of_find_matching_node_and_match()`, `of_address_to_resource()`, `of_get_property()`, and `for_each_of_range()`.

## Integration Points

- Marvell Ethernet, SATA, crypto, and other DMA-capable drivers consume `mv_mbus_dram_info*()` and `mvebu_mbus_get_*_win_info()` to translate physical addresses into target/attribute pairs understood by their own DMA windows.
- Platform or subsystem code can dynamically open and close CPU-device windows through the exported add/delete APIs.
- Firmware/device tree can describe fixed decode windows and PCIe apertures that this file installs into the live MBUS state.
- Debug tooling integrates through `/sys/kernel/debug/mvebu-mbus/{sdram,devices}` for post-boot visibility into the active address map.

## Risks

- Window programming is global singleton state, so conflicting dynamic allocations can break unrelated peripherals or obscure SDRAM visibility.
- The driver mixes power-of-two SDRAM windows with a separate non-overlap view for crypto-style DMA; callers must choose the correct API or they may program incorrect DMA ranges.
- Suspend/resume correctness depends on optional MBUS bridge resources being described for SoCs that need them; older DTs trigger degraded suspend support.
- DT `ranges` parsing silently skips entries with non-zero custom fields, so a binding mismatch can leave expected windows absent without a dedicated data structure to validate intent.

## Test/Build Signals

- Build signal: this file exports several GPL symbols and has both `fs_initcall()` and syscore registration, so successful kernel link and early boot are baseline checks.
- Boot/runtime signal: debugfs `sdram` and `devices` dumps should match board memory decode expectations after init or DT setup.
- Behavioral signal: callers using `mvebu_mbus_add_window_by_id()` or `mvebu_mbus_del_window()` should see deterministic success/failure based on overlap and free-slot availability.
- Power-management signal: suspend/resume should preserve active decode windows and optional MBUS bridge configuration on SoCs advertising `has_mbus_bridge`.
