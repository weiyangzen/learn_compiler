# Research: sources/linux/drivers/net/wireless/ath/ath5k/initvals.c

## Purpose

`initvals.c` stores chip- and radio-specific initial register tables and provides the dispatcher that writes them during hardware reset. Its job is to bring AR5210, AR5211, AR5212, and supported RF front ends into a known baseline state before higher-level DMA, PCU, PHY, queue, and calibration setup proceeds.

## Important APIs/Data Structures

- Large static `struct ath5k_ini` and `struct ath5k_ini_mode` arrays hold common and mode-specific register/value dumps for MAC and radio combinations.
- `ath5k_hw_ini_registers()` writes common tables and can skip PCU register ranges when `skip_pcu` is true.
- `ath5k_hw_ini_mode_registers()` writes mode-indexed values from `struct ath5k_ini_mode`.
- `ath5k_hw_write_initvals()` is the public entry point. It selects tables based on `ah->ah_version`, `ah->ah_radio`, and the requested driver mode.
- Radio cases include RF5111, RF5112, RF5413, RF2316, RF2413, RF2317, and RF2425.

## Control Flow

The public control flow starts in `ath5k_hw_write_initvals(ah, mode, skip_pcu)`. For AR5212-compatible devices, it writes the AR5212 mode-start table, then common-start values, then selects a radio-specific end table and baseband gain table. Some radios receive direct override writes after the generic RF2413/RF2425 tables, notably RF2316 and RF2317.

For AR5211, the function rejects unsupported modes greater than 2, writes AR5211 mode/common tables, and writes the RF5111 gain table. For AR5210, it writes only the AR5210 common table because mode-specific queue/reset handling is elsewhere.

The lower-level table writer handles read entries by reading clear-on-read registers and write entries by waiting through `AR5K_REG_WAIT(i)` before writing. When `skip_pcu` is set, registers inside `AR5K_PCU_MIN..AR5K_PCU_MAX` are skipped.

## Dependencies

- Depends on `struct ath5k_hw`, `struct ath5k_ini`, `struct ath5k_ini_mode`, radio/version enums, and driver mode indices from ath5k headers.
- Uses register I/O helpers and register constants from `reg.h`.
- Relies on array sizes through `ARRAY_SIZE()` and hardware wait macro `AR5K_REG_WAIT()`.
- The semantic correctness of the static tables depends on hardware documentation and prior ath5k/madwifi register dumps.

## Integration Points

- Reset code calls `ath5k_hw_write_initvals()` during warm reset before PCU and DMA initialization.
- PHY calibration and EEPROM-derived power setup assume these baseline RF/baseband registers are already programmed.
- `skip_pcu` allows reset/channel-change paths to avoid disturbing PCU state when caller logic requires that boundary.
- Queue and AR5210 mode setup are completed by other files after initvals are written.

## Risks

- The static tables are opaque hardware contracts; accidental value or ordering changes can cause silent radio failures.
- Mode index selection must match table dimensions exactly; AR5211 explicitly guards unsupported modes, but other table users depend on correct caller input.
- `skip_pcu` is range-based, so an incorrectly classified register can be skipped or written in the wrong reset phase.
- RF2316/RF2317 override writes are special cases that can be lost during refactoring because they are not represented as table data.

## Test/Build Signals

- Compile coverage verifies table symbols, register constants, and radio enum coverage.
- Reset smoke testing should verify every supported `ah_version`/`ah_radio` path reaches `0` or a deliberate `-EINVAL`.
- Hardware validation should include channel changes and resets with both `skip_pcu` values.
- Functional signals include successful attach, calibration completion, stable RX/TX, and lack of baseband/radio initialization warnings after reset.
