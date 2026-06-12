# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/spctrl/interface/ia_css_spctrl.h

## Purpose

`ia_css_spctrl.h` declares the public SP control interface for loading, starting, stopping, unloading, and querying firmware running on AtomISP scalar processors. It defines the firmware-load configuration object passed from higher-level camera subsystem code into the SP control implementation.

## Important APIs and Data Structures

The central data structure is `ia_css_spctrl_cfg`. It describes how a firmware image should be installed and started:

- `ddr_data_offset` identifies the data segment position inside the DDR firmware image.
- `dmem_data_addr` and `dmem_bss_addr` are SP DMEM destinations for initialized data and BSS.
- `data_size` and `bss_size` size those segments.
- `spctrl_config_dmem_addr` is the SP DMEM address where the initialization descriptor is written.
- `spctrl_state_dmem_addr` is the SP DMEM address used for SP software state.
- `sp_entry` is the SP firmware entry point.
- `code` and `code_size` point to the firmware image in host memory.
- `program_name` is retained for simulation/debug naming and is not used by hardware.

Declared APIs include `get_sp_code_addr()`, `ia_css_spctrl_load_fw()`, `sh_css_spctrl_reload_fw()`, `ia_css_spctrl_unload_fw()`, `ia_css_spctrl_start()`, `ia_css_spctrl_stop()`, `ia_css_spctrl_get_state()`, and `ia_css_spctrl_is_idle()`.

## Control Flow

This header itself contains no executable control flow. It defines the contract used by callers: create an `ia_css_spctrl_cfg`, pass it to `ia_css_spctrl_load_fw()` for a selected `sp_ID_t`, start execution with `ia_css_spctrl_start()`, observe state or idle status through the query functions, and later stop or unload firmware.

The `sh_css_spctrl_reload_fw()` declaration provides an ISP2401-specific path for reprogramming SP firmware registers from previously loaded context.

## Dependencies

The header includes `system_global.h` for platform-wide identifiers such as `sp_ID_t` and `ia_css_ptr`, `ia_css_err.h` for shared error conventions, and `ia_css_spctrl_comm.h` for the SP state enum and DMEM initialization structure shared with firmware-facing code.

## Integration Points

This is the interface consumed by AtomISP runtime code that manages SP firmware lifecycle. The implementation in `runtime/spctrl/src/spctrl.c` stores the configuration, allocates HMM memory for firmware, programs SP control registers, writes the DMEM initialization descriptor, and reads SP state.

The `ia_css_spctrl_cfg` layout is an integration boundary between firmware packaging code and SP control. Incorrect offsets, DMEM addresses, sizes, or entry points will propagate directly into hardware register and DMEM writes.

## Risks

The header declares `ia_css_spctrl_stop()` but the inspected implementation file does not define it, so the actual build may rely on another translation unit, a disabled configuration, or may expose a stale declaration.

The comments contain spelling issues but the more important risk is contract precision: fields are raw addresses, offsets, and sizes with no type-level validation. Callers must ensure alignment and consistency with generated firmware metadata.

`program_name` is a mutable `char *` even though it is not expected to be modified by hardware paths. Callers should ensure the lifetime remains valid if implementations retain the pointer.

## Test and Build Signals

Build validation should confirm that all declarations have definitions for the selected AtomISP configuration, especially `ia_css_spctrl_stop()`. Compile coverage also verifies that `sp_ID_t`, `ia_css_ptr`, and the shared communication types are available through included headers.

Functional tests should exercise valid and invalid SP IDs, firmware load/start/unload sequencing, reload after prior load, and state/idle queries against either hardware, emulation, or a mocked SP register layer.
