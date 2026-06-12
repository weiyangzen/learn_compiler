# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_ddc.c

## Purpose
`link_ddc.c` implements generic display communication services for DDC, I2C, AUX, I2C-over-AUX, SCDC access, and a fixed-VS retimer helper path. Its own file policy says it should stay at the protocol transport layer and avoid higher-level DP detection or training logic. The file owns `ddc_service` creation/destruction, transaction-mode decisions, splitting large EDID-sized payloads, selecting DMUB AUX versus legacy AUX transfer, and writing or reading HDMI SCDC registers.

## Important APIs/Data Structures
The central public APIs are `link_create_ddc_service`, `link_destroy_ddc_service`, `set_ddc_transaction_type`, `link_is_in_aux_transaction_mode`, `link_get_aux_defer_delay`, `link_query_ddc_data`, `link_aux_transfer_raw`, `link_aux_transfer_with_retries_no_mutex`, `try_to_configure_aux_timeout`, fixed-VS retimer helpers, and SCDC helpers. The private `struct i2c_payloads` wraps a `struct vector` of `struct i2c_payload`, with helpers for construction, append, access, count, and destruction. Constants and local branch-device string IDs drive converter-specific defer-delay workarounds.

## Control Flow
Construction obtains BIOS I2C info unless the link is DPIA, creates a GPIO DDC pin when possible, initializes flags, and records whether the connector is internal. `link_query_ddc_data` branches on AUX mode. In AUX mode it builds write and read `aux_payload`s and sends chunks via `submit_aux_command`, which splits requests by `DEFAULT_AUX_MAX_DATA_SIZE`. In native I2C mode it builds vector-backed I2C payloads and submits them through `dm_helpers_submit_i2c`. AUX raw transfer chooses DMUB when debug says so or no DDC pin exists; otherwise it uses DCE AUX. SCDC helpers perform small DDC transactions to set HDMI source version and TMDS scrambling/config status.

## Dependencies
The file includes `link_ddc.h`, `vector.h`, `dce/dce_aux.h`, `dal_asic_id.h`, `link_dpcd.h`, `dm_helpers.h`, and `atomfirmware.h`. It calls BIOS, GPIO, DM helpers, DCE AUX, DPCD core read/write, and timing/sleep helpers available through the display core environment.

## Integration Points
`ddc_service` is the transport object used by link detection, EDID access, DPCD access through AUX, HDMI SCDC setup, and retimer programming. It integrates with `dc_link` via `ddc_service->link`, with `dc_context` for BIOS/GPIO/DC caps, with DM for I2C and DMUB AUX paths, and with fixed-VS LTTPR code through vendor DPCD address helpers.

## Risks
The AUX path depends on correct chunking and MOT handling; mistakes can break EDID reads or I2C-over-AUX repeated-start behavior. Defer-delay workarounds are keyed on branch IDs, firmware revisions, and device names, so incorrect DPCD data can select the wrong delay. `try_to_configure_aux_timeout` dereferences DDC pin engine data after an endpoint check; callers must ensure a valid PHY DDC setup. Fixed-VS retimer address derivation maps encoded LTTPR counts and falls back to a base address if invalid.

## Test/Build Signals
Build signals are successful compilation against display core types, vector helpers, AUX helpers, HDMI SCDC constants, and GPIO APIs. Runtime signals include successful EDID/I2C reads, AUX retries on defers/timeouts, correct SCDC writes for HDMI clocks above and below 340 MHz, and fixed-VS retimer DPCD access completing without AUX errors.
