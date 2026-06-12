# Research: sources/linux/drivers/gpu/drm/msm/dsi/dsi_cfg.c

## Purpose

`dsi_cfg.c` maps detected MSM DSI hardware revisions to SoC-specific controller configuration data and host operation tables. It describes regulator supplies, bus clock names, register offsets, valid controller base addresses, and version-specific host callbacks for DSI v2, 6G, 6G v2, and 6G v2.9+ hardware.

## Important APIs/Data Structures

- Multiple `struct msm_dsi_config` instances define `io_offset`, regulator lists, bus clock names/counts, and `io_start` address matrices for known SoC variants.
- Regulator tables describe supplies such as `vdd`, `vdda`, `vddio`, `vcca`, `lab_reg`, `ibb_reg`, and `refgen` with optional load values.
- Host operation tables are `msm_dsi_v2_host_ops`, `msm_dsi_6g_host_ops`, `msm_dsi_6g_v2_host_ops`, and `msm_dsi_6g_v2_9_host_ops`.
- `dsi_cfg_handlers[]` maps `(major, minor)` hardware revisions to config and ops.
- `msm_dsi_cfg_get()` returns the matching handler by scanning the table from newest to oldest.

## Control Flow

`dsi_host.c` reads hardware version registers, then calls `msm_dsi_cfg_get(major, minor)`. The selected handler tells host initialization which regulators and clocks to request, how far to shift register offsets, how to identify controller id from MMIO base, which TX buffer allocation strategy to use, and how to set/enable/disable link clocks. Newer 6G v2.9+ handlers add special clock-parenting and clock initialization callbacks.

## Dependencies

The file depends on `dsi_cfg.h` and the host functions declared in `dsi.h`. Its table entries must match hardware version constants defined in `dsi_cfg.h` and MMIO base addresses expected by Device Tree bindings.

## Integration Points

- `dsi_host_get_id()` compares `dsi_ctrl` resource start against the selected config's `io_start` matrix.
- `dsi_clk_init()` uses `bus_clk_names`, `num_bus_clks`, and version-specific `clk_init_ver`.
- Power-on and command-transfer paths call the selected `link_clk_set_rate`, `link_clk_enable`, and `link_clk_disable` callbacks.
- TX/RX command paths use selected TX buffer and DMA base callbacks.
- Clock-rate calculation for PHY requests is selected through `calc_clk_rate`.

## Risks

- Wrong revision mapping can select incompatible clocks, register offsets, TX buffer type, or regulator supplies.
- `io_start` values are used to infer DSI id; missing or wrong base addresses can prevent host identification.
- Scanning from the end means duplicate major/minor entries prefer the latest table occurrence.
- OPP-based 6G clock rate handling and v2 direct clock setting are different enough that incorrect ops assignment can fail power-on or command transfer.

## Test/Build Signals

- Build coverage verifies every operation-table function exists and prototypes match.
- Probe tests should show detected hardware revision resolving to a non-null config handler.
- Per-SoC tests should verify regulator acquisition, bus clock acquisition, id detection, register offset application, and link clock bring-up.
- Command-transfer tests should cover both v2 coherent DMA buffers and 6G GEM/IOMMU TX buffers.
