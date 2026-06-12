# Research: sources/linux/drivers/mmc/host/sdhci-of-ma35d1.c

## Purpose

This file is the Nuvoton MA35D1 SDHCI platform driver. It provides the SDHCI glue needed for MA35-specific command conflict control, ADMA boundary handling, voltage-switch pinctrl, tuning reset requirements, reset control, optional system-controller voltage-stable setup, and DMA burst programming.

## Important APIs/Data Structures

- `struct ma35_priv` stores the reset controller and optional pinctrl states for default and UHS signaling.
- `struct ma35_restore_data` and `restore_data[]` describe registers that must be saved and restored around a controller reset before tuning.
- `ma35_adma_write_desc()` splits ADMA descriptors that cross 128 MB boundaries.
- `ma35_set_clock()` toggles `MA35_SDHCI_CMD_CONFLICT_CHK` depending on whether the requested clock exceeds 52 MHz.
- `ma35_start_signal_voltage_switch()` selects pinctrl state before delegating to generic SDHCI voltage switching.
- `sdhci_ma35_ops` supplies MA35 clock, ADMA, voltage-switch, and generic SDHCI operation hooks.

## Control Flow

`ma35_probe()` allocates the platform host, increases ADMA descriptor capacity for boundary splitting, obtains an optional clock, parses MMC and SDHCI OF properties, obtains an exclusive reset control, and initializes optional pinctrl states. If 1.8 V is not disabled, it looks up the `"nuvoton,sys"` syscon and sets a voltage-stable bit, then installs the MA35 voltage-switch callback. It always installs the tuning callback and registers the host with `sdhci_add_host()`.

After successful host registration, probe programs `MA35_SDHCI_MBIUCTL` to allow INCR16 and INCR8 bus bursts. Removal unregisters the host and explicitly disables the card clock.

The tuning path saves selected SDHCI and MA35 registers, asserts/deasserts the reset line, restores those registers, and then calls `sdhci_execute_tuning()`. This sequence addresses a hardware limitation requiring reset before tuning without losing core state.

## Dependencies

The driver depends on MMC/SDHCI platform APIs, clocks, reset controls, DMA mask helpers, syscon/regmap, pinctrl, OF match data, and delay helpers. It includes `sdhci.h` for generic SDHCI definitions and `sdhci-pltfm.h` for platform allocation/registration.

## Integration Points

The OF compatible is `"nuvoton,ma35d1-sdhci"`. Device-tree integration may provide an optional clock, a reset control, pinctrl states named `"default"` and `"state_uhs"`, and a `"nuvoton,sys"` phandle for enabling 1.8 V stable signaling. The MMC core sees MA35-specific host ops for tuning and, conditionally, voltage switching.

## Risks

The tuning save/restore table is sensitive to register width and completeness; missing a register can cause tuning to pass but leave runtime state inconsistent. The ADMA boundary workaround must match the controller's actual DMA limitation. Voltage switching depends on pinctrl states being present and valid; missing states are tolerated, so board errors may surface only as high-speed signaling failures. Programming bus bursts after `sdhci_add_host()` means early host setup runs before the final MA35 burst settings are applied.

## Test/Build Signals

Build coverage requires MMC SDHCI platform, Nuvoton MA35 support, clocks, reset, pinctrl, syscon/regmap, and DMA helpers. Runtime tests should verify probe with and without optional pinctrl/syscon, 1.8 V switching, HS200/SDR tuning through the reset path, transfers crossing 128 MB DMA boundaries, command behavior above and below 52 MHz, and clean removal with card clock disabled.
