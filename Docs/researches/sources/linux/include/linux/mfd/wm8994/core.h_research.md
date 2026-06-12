# Research: sources/linux/include/linux/mfd/wm8994/core.h

## Purpose

`core.h` defines the central WM8994-family MFD device interface. It identifies supported chip variants, declares the core state structure, assigns interrupt indexes, provides small regmap-based I/O helpers, wraps IRQ request/free operations, and declares IRQ subsystem initialization/teardown entry points.

## Important APIs/Data Structures

- `enum wm8994_type` distinguishes `WM8994`, `WM8958`, and `WM1811`.
- Device sizing macros include `WM8994_NUM_GPIO_REGS`, `WM8994_NUM_LDO_REGS`, and `WM8994_NUM_IRQ_REGS`.
- Interrupt indexes cover thermal shutdown/warning, mic detect/short, FLL/SRC locks, DRC signal detect, FIFO error, write-sequencer completion, and DCS completion.
- `WM8994_IRQ_GPIO(x)` maps chip GPIO numbers into IRQ indexes after `WM8994_IRQ_TEMP_WARN`; the comment states GPIOs are numbered from 1 to 11.
- `struct wm8994` stores platform data, chip identity, parent device, regmap, LDO behavior flags, GPIO/IRQ bases, primary IRQ, regmap IRQ data, edge IRQ domain, suspend state, DBVDD regulator, and bulk supplies.
- Inline I/O helpers are `wm8994_reg_read()`, `wm8994_reg_write()`, `wm8994_bulk_read()`, `wm8994_bulk_write()`, and `wm8994_set_bits()`.
- Inline IRQ helpers are `wm8994_request_irq()` and `wm8994_free_irq()`.
- Non-inline IRQ lifecycle functions are `wm8994_irq_init()` and `wm8994_irq_exit()`.

## Control Flow

Core probe code populates `struct wm8994`, initializes regmap and supplies, then calls `wm8994_irq_init()` if IRQ support is available. Child drivers use the inline register helpers for normal I/O. IRQ consumers call `wm8994_request_irq()`, which checks `irq_data`, maps the logical WM8994 IRQ through `regmap_irq_get_virq()`, and requests a threaded IRQ with a rising trigger and no primary handler. Removal or child teardown calls `wm8994_free_irq()` and eventually `wm8994_irq_exit()`.

## Dependencies

- Includes `<linux/mutex.h>`, `<linux/interrupt.h>`, and `<linux/regmap.h>`.
- Includes `<linux/mfd/wm8994/pdata.h>` for embedded `struct wm8994_pdata`.
- Forward-declares regulator and IRQ-domain types used by pointer.
- Depends on regmap and regmap-irq for all helper operations and virtual IRQ mapping.

## Integration Points

- WM8994 MFD core and child drivers share one `struct wm8994`.
- Audio, GPIO, regulator, and IRQ child functions use the shared regmap and platform data fields.
- Board/platform data is embedded in the core state rather than referenced externally.
- `gpio_base` and `irq_base` connect legacy platform numbering to GPIO and IRQ child devices.
- `edge_irq` and `irq_gpio` support hosts that only provide edge-triggered IRQ behavior.

## Risks

- `wm8994_reg_read()` returns either a negative error or a non-negative register value; callers must not treat all integers as successful data.
- `wm8994_bulk_write()` uses `regmap_raw_write()` with `count * sizeof(u16)`, so callers must provide correctly ordered 16-bit register data for the bus/regmap format.
- `wm8994_request_irq()` returns `-EINVAL` when IRQ data is absent; child drivers must handle configurations without IRQ support.
- `WM8994_IRQ_GPIO(x)` assumes one-based GPIO numbering; passing zero creates an IRQ index that collides with `WM8994_IRQ_TEMP_WARN`.

## Test/Build Signals

- Build coverage comes from WM8994 core, IRQ, GPIO, regulator, and codec users including this header.
- Unit or static checks should cover error handling for `wm8994_reg_read()` and absent `irq_data`.
- Runtime validation should exercise probe, suspend/resume state preservation, register reads/writes/bulk transfers, IRQ initialization, logical-to-virtual IRQ mapping, and IRQ teardown.
