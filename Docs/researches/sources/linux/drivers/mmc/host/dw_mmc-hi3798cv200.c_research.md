# Research: sources/linux/drivers/mmc/host/dw_mmc-hi3798cv200.c

## Purpose

Adds HiSilicon Hi3798CV200-specific clock phase, DDR, HS400, and tuning behavior to the common DW MMC platform driver.

## Important APIs and Data Structures

- `struct hi3798cv200_priv` stores `ciu-sample` and `ciu-drive` clocks.
- `dw_mci_hi3798cv200_init()` allocates private state, gets/enables the sample and drive clocks, and attaches it to `host->priv`.
- `dw_mci_hi3798cv200_set_ios()` updates DW MMC UHS, phase, and DDR/HS400 registers and sets drive clock phase for selected timing modes.
- `dw_mci_hi3798cv200_execute_tuning()` scans sample clock phases in 45-degree increments and selects the midpoint of a valid window.
- `hi3798cv200_data` installs `.init`, `.set_ios`, `.execute_tuning`, and `MMC_CAP_CMD23`.

## Control Flow

Probe registers the platform device with `dw_mci_pltfm_register()` and the Hi3798CV200 driver data. Common DW probe calls the init callback to enable phase clocks. Later, MMC `set_ios` calls adjust DDR and HS400 register bits and drive phase. Tuning tests eight sample phases with `mmc_send_tuning()`, detects rising/falling pass-window edges, programs the selected sample phase, and clears interrupt status.

## Dependencies

The file depends on Linux clk APIs, MMC timing constants, platform driver support, and DW MMC register helpers/macros from `dw_mmc.h` and `dw_mmc-pltfm.h`.

## Integration Points

It binds `"hisilicon,hi3798cv200-dw-mshc"` and integrates with `dw_mmc.c` exclusively through `struct dw_mci_drv_data`. Remove disables the two prepared clocks before delegating to the common platform remove path.

## Risks

Tuning assumes a single contiguous or wraparound valid window over eight 45-degree phases. Missing or failing sample/drive clocks abort probe. Drive phase defaults are hard-coded for legacy/HS and HS200 modes; unsupported timing modes depend on prior/default clock state.

## Test and Build Signals

Runtime probe should show both clocks acquired and enabled. Functional signals include successful tuning logs, stable HS200/HS400 operation, correct cleanup on remove, and interrupt status being cleared around each tuning command.
