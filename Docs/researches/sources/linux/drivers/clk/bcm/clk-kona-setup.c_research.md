# Research: sources/linux/drivers/clk/bcm/clk-kona-setup.c

## Purpose
Performs DT-time setup, validation, registration, and teardown for Broadcom Kona CCU clocks. It turns static `kona_clk` and `ccu_data` descriptions into CCF-visible clocks and rejects inconsistent register metadata before registration.

## Important APIs/Data Structures
- Validation helpers for offsets and bitfields: `ccu_data_offsets_valid()`, `bit_posn_valid()`, `bitfield_valid()`, `gate_valid()`, `div_valid()`, `sel_valid()`, `trig_valid()`.
- Parent processing path: `parent_process()` and `clk_sel_setup()`.
- Registration/teardown helpers: `kona_clk_setup()`, `ccu_clks_teardown()`, `kona_ccu_teardown()`.
- Exported entry point: `kona_dt_ccu_setup(struct ccu_data *ccu, struct device_node *node)`.

## Control Flow
`kona_dt_ccu_setup()` resolves the register resource from DT, stores the mapped range into `ccu->range`, validates CCU metadata, maps the register window, and iterates `ccu->kona_clks[]` to register each defined clock. For peripheral clocks, `peri_clk_setup()` builds parent name and selector tables, then `kona_clk_valid()` checks gate/divider/selector/trigger coherence before `clk_hw_register()`. After all clocks are registered it installs an `of_clk` provider and calls `kona_ccu_init()` to push initial hardware state. Error paths unwind providers, unmap MMIO, unregister clocks, and free dynamically allocated selector metadata.

## Dependencies
- Uses `clk-kona.h` data structures and exported `kona_ccu_init()`.
- Relies on DT resource helpers, MMIO mapping, CCF registration, and standard allocation APIs.
- Couples closely to runtime semantics from `clk-kona.c`, especially trigger/gate/divider expectations.

## Integration Points
- This is the bridge between SoC-specific CCU tables and the generic Kona runtime driver.
- Supplies `of_clk_kona_onecell_get()` as the provider callback for consumers referencing CCU clock indices.

## Risks
- Registration ignores the return value of `kona_clk_setup()` in the main loop; failures are left to later provider/init stages and can produce partially populated clock arrays.
- Validation mutates metadata in-place in some warning cases, such as clearing unnecessary selectors or triggers.
- Parent selector mapping depends on `BAD_CLK_NAME` placeholders and source-order encoding, so bad parent arrays lead to wrong mux translation.

## Test/Build Signals
- No formal tests are present.
- Strong runtime signals come from detailed `pr_err()`/`pr_warn()` messages on invalid offsets, missing triggers, impossible parent layouts, and provider registration failure.
- This file is only meaningful when a SoC setup file calls `kona_dt_ccu_setup()` during DT init.
