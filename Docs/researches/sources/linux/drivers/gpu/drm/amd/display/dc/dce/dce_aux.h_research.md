# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_aux.h

## Purpose
Defines the DCE AUX engine register interface, object layout, timeout constants, and exported AUX transfer functions used by DisplayPort DDC service code.

## Important APIs/data structures
- `struct dce110_aux_registers`, `struct dce110_aux_registers_mask`, and `struct dce110_aux_registers_shift` describe AUX register addresses and fields.
- `struct dce_aux` is the generic DCE AUX object with instance id, active DDC, context, delay/defer policy, and function table.
- `struct aux_engine_dce110` embeds `struct dce_aux` and adds DCE110 register metadata plus polling timeout.
- `struct dce_aux_funcs` exposes optional timeout configuration and destroy hooks.
- Public functions include `dce110_aux_engine_construct()`, `dce110_engine_destroy()`, `dce_aux_transfer_raw()`, `dce_aux_transfer_dmub_raw()`, and `dce_aux_transfer_with_retries()`.

## Control flow
The header contributes macro-expanded register metadata and declares the function table. Runtime control flow lives in `dce_aux.c`, where these definitions drive AUX ownership, request submission, timeout configuration, and retry handling.

## Dependencies
Includes GPIO service interfaces and `inc/hw/aux_engine.h`. The macro lists depend on generated ASIC register symbols and field suffixes. Multiple mask lists support DCE10, DCE11/12, DCN10, and later DCN register naming differences.

## Integration points
Resource construction expands `AUX_COMMON_REG_LIST*` and mask lists to instantiate per-DDC AUX engines. DDC service code obtains these engines from `dc->res_pool->engines[]` and calls the exported transfer helpers.

## Risks
The register macro sets vary subtly by ASIC generation; duplicated or omitted fields can break register access while still compiling. `struct dce_aux_funcs` has a `destroy` signature taking `struct aux_engine **`, while `dce110_engine_destroy()` takes `struct dce_aux **`, so users should rely on actual assigned callbacks. Timeout constants encode DP-spec and hardware-polling assumptions.

## Test/build signals
Compile-time validation comes from ASIC resource files expanding the register/mask lists and from users including the prototypes. Runtime validation is successful DP AUX traffic, timeout override behavior on configurable engines, and no ownership conflicts with DMCU/DMUB.
