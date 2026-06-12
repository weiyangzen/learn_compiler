# Research: sources/linux/drivers/mmc/host/dw_mmc-starfive.c

## Purpose

Provides StarFive JH7110-specific DW MMC extensions for DDR clock-rate handling and sample-phase tuning through `UHS_REG_EXT`.

## Important APIs and Data Structures

- `dw_mci_starfive_set_ios()` changes `ciu_clk` behavior for DDR52/DDR50 timing, using 100 MHz for near-52 MHz DDR operation when possible.
- `dw_mci_starfive_set_sample_phase()` writes a 5-bit sample phase field in `UHS_REG_EXT` and waits for timing to settle.
- `dw_mci_starfive_execute_tuning()` scans 32 delay-chain positions, records the first valid rise and fall, chooses the midpoint, and programs it.
- `starfive_data` installs `MMC_CAP_CMD23`, `.set_ios`, and `.execute_tuning`.

## Control Flow

Probe calls `dw_mci_pltfm_register()` with StarFive driver data. During DDR `set_ios`, the callback may set `ciu_clk` directly and update `host->bus_hz`; non-DDR modes use the internal divider path. Tuning iterates all sample phases, clears interrupt status, calls `mmc_send_tuning()`, identifies a contiguous passing window, and leaves the hardware programmed to either the midpoint or default zero on failure.

## Dependencies

The file depends on clk APIs, bitfield helpers, delay helpers, MMC host/timing definitions, regmap/syscon includes, platform device support, and DW MMC common/platform headers.

## Integration Points

It binds `"starfive,jh7110-mmc"` and plugs into the common DW MMC core through `struct dw_mci_drv_data`.

## Risks

The tuning algorithm records only one pass window and uses `smpl_fall = grade - 1` if the valid window reaches the end. If no valid phase exists, it programs phase zero and returns `-EINVAL`. DDR clock-rate adjustment logs only debug output on `clk_set_rate()` failure and then relies on the existing divider behavior.

## Test and Build Signals

Runtime signals include successful binding, DDR clock-rate changes, tuning success with a selected delay value, and cleared interrupt status after each tuning attempt. Build coverage should include the DW MMC platform core and StarFive compatible.
