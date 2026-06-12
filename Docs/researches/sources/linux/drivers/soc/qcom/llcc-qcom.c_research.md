# Research: sources/linux/drivers/soc/qcom/llcc-qcom.c

## Purpose
This file is the Qualcomm Last Level Cache Controller platform driver. It binds SoC-specific LLCC slice configuration tables to MMIO regmaps, programs slice attributes during probe, exposes slice descriptors to cache clients, and optionally registers the LLCC EDAC child device.

## Important APIs/data structures
The exported client API is `llcc_slice_getd()`, `llcc_slice_putd()`, `llcc_slice_activate()`, `llcc_slice_deactivate()`, `llcc_get_slice_id()`, and `llcc_get_slice_size()`. `struct llcc_slice_config` describes one SCT entry: usecase ID, slice ID, maximum capacity, ways, priority, fixed-size behavior, activation-on-init, write-SCID behavior, stale/MRU/allocation policy bits, and optional parent slice grouping. `struct qcom_llcc_config` groups an SCT table with register offsets, EDAC offsets, bank count, flags such as `skip_llcc_cfg`, `no_edac`, and broadcast-register behavior. `struct qcom_sct_config` supports one or more LLCC configurations per compatible.

The driver holds a process-global `drv_data` pointer. That global is intentionally initialized as `-EPROBE_DEFER`, becomes the probed `struct llcc_drv_data`, and is reset to `-ENODEV` on remove or probe failure.

## Control flow
Probe refuses a second instance, allocates `drv_data`, maps the first bank, picks the SoC config from the OF match data, then selects an indexed config through the `multi-chan-ddr` NVMEM cell when present. It determines the LLCC bank count either from static config or from `LLCC_COMMON_STATUS0`, maps per-bank regmaps, maps the broadcast regmap, and for IP version 4.1+ optionally maps a broadcast-AND regmap.

After descriptors are allocated, `qcom_llcc_cfg_program()` iterates every SCT entry. Pre-v6 hardware uses `_qcom_llcc_cfg_program()` to write ATTR0/ATTR1/ATTR2 and legacy algorithm registers. v6 hardware uses `_qcom_llcc_cfg_program_v6()` with offset-table based ATTR0-ATTR3 and per-32-slice algorithm register spacing. If a slice has `activate_on_init`, the driver gets its descriptor and activates it.

Runtime activation/deactivation is reference counted under `drv_data->lock`. The first activation writes an activate opcode through `llcc_update_act_ctrl()`, and the final deactivate writes a deactivate opcode. Status polling waits for completion, with extra handling for LLCC version 4.1+.

## Dependencies
The driver depends on platform resources for LLCC bank MMIO regions, optional broadcast and broadcast-AND regions, OF compatible match data, NVMEM for multi-channel DDR configuration selection, regmap MMIO helpers, mutexes/refcounts, and the public Qualcomm LLCC header types. EDAC integration depends on registering a `qcom_llcc_edac` platform child using the populated `drv_data`.

## Integration points
Client drivers use exported slice APIs by `usecase_id` rather than touching SCT tables. Device tree selects one of the many SoC tables, including glymur, ipq5424, kaanapali, qcs615, qcs8300, qdu1000 variants, sa8775p, sar1130p, sar2130p, sc7xxx/sc8xxx, sdm*, sm*, and x1e80100. EDAC consumes the same `drv_data` and register offsets when `no_edac` is not set.

## Risks
The global singleton means only one LLCC device can be active and stale external descriptors become invalid after remove. The configuration tables are large and hardware-specific, so wrong slice IDs, capacities, parent IDs, or version flags can silently program bad cache policy. Capacity is divided by `num_banks`, so an incorrect bank count changes all slice sizes. For v6, register offset arrays must match the enum order. `llcc_slice_putd()` is a no-op, so lifecycle correctness relies on the global driver lifetime and activation reference counts.

## Test/build signals
Build coverage should include this file with the Qualcomm LLCC Kconfig option and representative DT compatibles. Runtime signals are successful probe, absence of regmap write/poll errors, successful slice activation/deactivation from client drivers, correct handling of optional NVMEM config index, and optional creation of the `qcom_llcc_edac` child only on supported platforms.
