# Research: sources/linux/drivers/auxdisplay/charlcd.h

## Purpose
Defines the generic character-LCD abstraction shared by the auxdisplay drivers: feature flags, enums, the core `struct charlcd`, and the required `struct charlcd_ops` contract.

## Important APIs/data structures
- Flag bits `LCD_FLAG_B/C/D/F/N/L` model blink, cursor, display, font, line count, and backlight state.
- Enums `charlcd_onoff`, `charlcd_shift_dir`, `charlcd_fontsize`, and `charlcd_lines` normalize common control operations.
- `struct charlcd` stores the ops table, optional character conversion map, geometry, cursor address, and opaque driver data.
- `struct charlcd_ops` is the central hardware contract: basic rendering, cursor movement, mode toggles, geometry changes, and custom glyph programming.
- Public API declarations expose allocation, registration, backlight control, and timed backlight poke support.

## Control flow
- This header itself has no executable flow, but it defines the call graph shape used by `charlcd.c`: the core tracks cursor and state, then delegates all actual panel I/O through `charlcd_ops`.
- The `drvdata`/`charlcd_alloc()` model makes hardware drivers responsible for storing transport-specific state behind the generic object.

## Dependencies
- Pure interface header; relies only on forward declarations and common kernel C types.
- Consumed by `charlcd.c`, `hd44780_common.c`, `hd44780.c`, `lcd2s.c`, and `panel.c`.

## Integration points
- Serves as the stable contract between the character-LCD core and each hardware-specific transport driver.
- The optional `char_conv` table allows charset adaptation without changing generic control flow.

## Risks
- The interface assumes synchronous, mostly infallible low-level operations; many ops return `int`, but the core often advances internal state optimistically after a zero return only.
- There is no explicit locking model in the interface, so transport drivers must enforce their own serialization if needed.

## Test/build signals
- Build success across consumers is the main signal: missing ops or structure changes will break multiple auxdisplay drivers immediately.
- Runtime completeness is checked indirectly when `charlcd_register()` requires a valid `init_display` op and later exercises most ops through boot-message output.
