# Research: sources/linux/drivers/auxdisplay/img-ascii-lcd.c

## Purpose
Provides board-specific support for several Imagination/MIPS ASCII LCD implementations by adapting each board’s register-access model to the generic `linedisp` core.

## Important APIs/data structures
- `struct img_ascii_lcd_config`: per-board configuration containing character count, register-access style, and update ops.
- `struct img_ascii_lcd_ctx`: per-device state with embedded `linedisp` plus either an MMIO base or a `regmap` and offset.
- Board update callbacks `boston_update()`, `malta_update()`, and `sead3_update()`.
- SEAD3-specific wait helpers `sead3_wait_sm_idle()` and `sead3_wait_lcd_idle()` synchronize with the CPLD/LCD state machine.

## Control flow
- Probe selects the board config from OF match data, allocates context, resolves either direct MMIO or parent-syscon regmap access, and registers a `linedisp`.
- Each `linedisp` update callback writes the current display buffer in the board’s required format:
  - Boston writes a packed 64-bit or split 32-bit value directly.
  - Malta writes one character per register stride via regmap.
  - SEAD3 waits for idle, programs the DRAM address, then writes character data.
- For backward compatibility, probe also creates a sysfs link named `message` pointing to the child `linedisp` device.
- Remove drops the compatibility link and unregisters the line display.

## Dependencies
- `linedisp` core.
- Platform-device resources, OF match data, regmap, syscon, and MMIO helpers.
- Board-specific parent topology for syscon-backed cases.

## Integration points
- Reuses `linedisp` for scrolling, sysfs `message`, and initialization text while keeping board hardware access isolated.
- The compatibility sysfs link suggests older userspace expected `message` on the parent device instead of the child `linedisp.N`.

## Risks
- Board update functions assume fixed character counts and register layouts; wrong match data or parent regmap wiring will silently misdrive hardware.
- SEAD3 update loops can stall on busy bits and only report ratelimited errors after the fact.
- The Boston path uses raw casts of the buffer to `u64`/`u32`, which assumes alignment and native-endian interpretation are acceptable for the target boards.

## Test/build signals
- OF-compatible matching (`img,boston-lcd`, `mti,malta-lcd`, `mti,sead3-lcd`) is the main instantiation signal.
- Probe fails if syscon/offset resources are missing for external-regmap boards.
- `MODULE_IMPORT_NS("LINEDISP")` and successful `linedisp_register()` are the clearest build/runtime integration checks.
