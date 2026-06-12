# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/spctrl/src/spctrl.c

## Purpose

`spctrl.c` implements the host-side control path for AtomISP scalar processor firmware. It loads firmware into HMM/DDR memory, records per-SP boot metadata, programs SP icache and control registers, writes the DMEM initialization descriptor, starts execution, unloads firmware memory, and exposes simple state/idle queries.

## Important APIs and Data Structures

The private `struct spctrl_context_info` stores per-SP runtime context:

- `dmem_config` is the `ia_css_sp_init_dmem_cfg` payload later written into SP DMEM.
- `spctrl_config_dmem_addr` is the DMEM address for that payload.
- `spctrl_state_dmem_addr` is the DMEM address intended for software state.
- `sp_entry` is the firmware entry point.
- `code_addr` and `code_size` describe the HMM/DDR firmware allocation.
- `program_name` carries simulation/debug metadata.

Two static arrays hold global SP state: `spctrl_cofig_info[N_SP_ID]` stores context per SP, and `spctrl_loaded[N_SP_ID]` tracks whether firmware is currently loaded.

Implemented public APIs include `ia_css_spctrl_load_fw()`, `sh_css_spctrl_reload_fw()`, `get_sp_code_addr()`, `ia_css_spctrl_unload_fw()`, `ia_css_spctrl_start()`, `ia_css_spctrl_get_state()`, and `ia_css_spctrl_is_idle()`.

## Control Flow

`ia_css_spctrl_load_fw()` validates the SP ID and configuration pointer, clears the stored code address, copies segment addresses and sizes into the per-SP DMEM config, and stores the firmware-control DMEM addresses. It allocates HMM memory of `code_size`, stores the caller's firmware image into that allocation, validates that `ia_css_ptr` fits into `hrt_data`, and checks that the computed DDR data address is aligned to `HIVE_ISP_DDR_WORD_BYTES`. On success, it stores the entry point, code address, and program name, then programs the SP icache base register and invalidates icache before marking the SP loaded.

`sh_css_spctrl_reload_fw()` reprograms the SP icache base and invalidation bit from the saved context, then marks the SP loaded. It does not validate the SP ID or code address.

`ia_css_spctrl_start()` validates that the SP is in range and loaded. It writes the saved `dmem_config` into SP DMEM at `spctrl_config_dmem_addr`, writes `sp_entry` to `SP_START_ADDR_REG`, and sets `SP_RUN_BIT` and `SP_START_BIT` in `SP_SC_REG`.

`ia_css_spctrl_unload_fw()` validates that firmware is loaded, frees the saved HMM allocation if present, clears the code address, and marks the SP unloaded.

`ia_css_spctrl_get_state()` returns terminated for invalid SP IDs. For `SP0_ID`, it reads `sp_sw_state` from SP DMEM using `sp_address_of(sp_sw_state)` and returns that value. Other valid SP IDs currently return the initialized local value `0`, which maps to terminated.

`ia_css_spctrl_is_idle()` asserts the SP ID is valid, then reads `SP_IDLE_BIT` from the SP status/control register.

## Dependencies

The file depends on HMM APIs from `hmm.h` for firmware allocation, storage, and freeing. It uses `sp.h` with `__INLINE_SP__` for SP register and DMEM access helpers such as `sp_ctrl_store()`, `sp_ctrl_setbit()`, `sp_ctrl_getbit()`, `sp_dmem_store()`, `sp_dmem_load_uint32()`, and `sp_address_of()`.

Other dependencies include `ia_css_types.h`, `assert_support.h`, `ia_css_spctrl.h`, and `ia_css_debug.h`. It also relies on platform constants and types such as `N_SP_ID`, `SP0_ID`, `SP_ICACHE_ADDR_REG`, `SP_ICACHE_INV_REG`, `SP_START_ADDR_REG`, `SP_SC_REG`, `SP_RUN_BIT`, `SP_START_BIT`, `SP_IDLE_BIT`, `hrt_data`, `mmgr_NULL`, and `HIVE_ISP_DDR_WORD_BYTES`.

## Integration Points

This file implements most of the interface declared in `runtime/spctrl/interface/ia_css_spctrl.h`. Higher-level AtomISP setup code supplies firmware metadata in `ia_css_spctrl_cfg`, and this implementation turns that metadata into HMM allocations, SP DMEM descriptors, and SP register programming.

The DMEM config structure comes from `ia_css_spctrl_comm.h`, making this file a bridge between host driver metadata and firmware-side initialization logic. Firmware generation must produce offsets, sizes, entry points, and state-symbol addresses compatible with the values written here.

## Risks

`spctrl_cofig_info` appears misspelled but consistently used. More significantly, the global arrays have no locking, so concurrent load/start/unload/reload operations for the same SP can race.

`ia_css_spctrl_load_fw()` overwrites `code_addr` with `mmgr_NULL` before allocating new firmware, without freeing any previously loaded allocation. If load is called twice for the same SP without unload, the earlier allocation can leak.

`sh_css_spctrl_reload_fw()` lacks SP ID bounds checking and does not verify a valid saved firmware address before programming hardware registers.

`get_sp_code_addr()` lacks SP ID validation and can read outside the context array for invalid input.

`ia_css_spctrl_get_state()` saves `spctrl_state_dmem_addr` to a local variable but does not use it for the actual read. It reads the compiled symbol address for `sp_sw_state` only when `sp_id == SP0_ID`; state for other SPs is effectively reported as terminated.

`ia_css_spctrl_is_idle()` relies on an assertion for bounds checking and may read invalid registers in non-assert builds if passed an invalid SP ID.

The public header declares `ia_css_spctrl_stop()`, but this implementation does not define it.

## Test and Build Signals

Build signals include successful resolution of SP register constants, inline SP helpers, HMM APIs, and the `sp_sw_state` firmware symbol address. Link validation should confirm whether `ia_css_spctrl_stop()` is provided elsewhere.

Runtime tests should cover invalid SP IDs, null configuration rejection, HMM allocation failure, successful load/start/unload sequence, load alignment failure cleanup, pointer-size validation, reload behavior, and repeated load without unload. Hardware or emulation tests should verify that icache base/invalidation registers, start address, run/start bits, and DMEM initialization payload are written as expected.
