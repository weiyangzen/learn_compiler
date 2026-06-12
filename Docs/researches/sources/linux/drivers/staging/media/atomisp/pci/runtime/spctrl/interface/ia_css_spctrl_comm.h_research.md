# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/spctrl/interface/ia_css_spctrl_comm.h

## Purpose

`ia_css_spctrl_comm.h` defines communication data shared by host SP-control code and SP initialization logic. It provides the SP software-state enum and the packed semantic layout of the DMEM initialization descriptor that tells SP firmware where its data and BSS segments live.

## Important APIs and Data Structures

`ia_css_spctrl_sp_sw_state` enumerates SP software lifecycle states:

- `IA_CSS_SP_SW_TERMINATED`
- `IA_CSS_SP_SW_INITIALIZED`
- `IA_CSS_SP_SW_CONNECTED`
- `IA_CSS_SP_SW_RUNNING`

`struct ia_css_sp_init_dmem_cfg` contains the initialization payload written into SP DMEM:

- `ddr_data_addr` points to the firmware data segment in DDR/HMM memory.
- `dmem_data_addr` and `dmem_bss_addr` identify SP DMEM destinations.
- `data_size` and `bss_size` size the copied/cleared regions.
- `sp_id` identifies the target scalar processor.

`SIZE_OF_IA_CSS_SP_INIT_DMEM_CFG_STRUCT` expresses the expected ABI size, and `static_assert()` enforces that the C structure matches the calculated contract.

## Control Flow

The header has no runtime control flow. Its compile-time control is the `static_assert()`, which fails the build if type sizes or padding make `struct ia_css_sp_init_dmem_cfg` diverge from the expected firmware ABI.

At runtime, the structure is populated by SP-control loading code and then written into SP DMEM before the SP program is started.

## Dependencies

The header includes `<linux/build_bug.h>` for `static_assert()` support and `<type_support.h>` for `ia_css_ptr`, `sp_ID_t`, `SIZE_OF_IA_CSS_PTR`, and fixed-width integer types.

## Integration Points

The structure is used by `spctrl.c` as the `dmem_config` field inside per-SP context. `ia_css_spctrl_start()` writes it to the address supplied in the firmware configuration. Firmware-side initialization code must interpret the same layout and sizes.

The state enum is returned through the public `ia_css_spctrl_get_state()` API declared in `ia_css_spctrl.h`, giving higher-level AtomISP code a shared vocabulary for SP lifecycle status.

## Risks

This is an ABI-sensitive header. Changes to `ia_css_ptr`, `sp_ID_t`, field order, compiler packing, or target architecture padding can break host/SP agreement. The `static_assert()` protects size, but it does not prove field offsets match firmware expectations unless those are implied by the same layout rules.

The size macro uses `uint32_t` while the fields use `u32`; this is normally equivalent in this codebase but still depends on shared type definitions remaining stable.

## Test and Build Signals

The primary build signal is the static assertion. Any failure indicates an ABI mismatch that must be resolved before SP firmware initialization can be trusted.

Runtime validation should confirm that firmware receives correct `ddr_data_addr`, DMEM destinations, segment sizes, and `sp_id` when `ia_css_spctrl_start()` writes the descriptor.
