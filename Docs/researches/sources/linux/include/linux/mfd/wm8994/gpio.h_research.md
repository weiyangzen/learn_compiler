# Research: sources/linux/include/linux/mfd/wm8994/gpio.h

## Purpose

`gpio.h` defines WM8994-family GPIO configuration constants. It gives the maximum GPIO count, alternate-function selector values, and the bit fields used to configure each GPIO register.

## Important APIs/Data Structures

- `WM8994_GPIO_MAX` declares 11 GPIOs.
- Function selectors include pin-specific mode, GPIO, SDOUT, IRQ, temperature, MICBIAS detect/short events, FLL/SRC lock outputs, DRC activity, write-sequencer status, FIFO error, OPCLK, thermal warning, DCS done, and FLL outputs.
- Per-pin field macros include direction `WM8994_GPN_DIR`, pull-up `WM8994_GPN_PU`, pull-down `WM8994_GPN_PD`, polarity `WM8994_GPN_POL`, output configuration `WM8994_GPN_OP_CFG`, debounce `WM8994_GPN_DB`, level `WM8994_GPN_LVL`, and function selector `WM8994_GPN_FN_MASK`.
- Each field has mask, shift, and width macros for masked register updates.

## Control Flow

The header contains no executable code. GPIO driver flow is implied: validate the GPIO number against `WM8994_GPIO_MAX`, choose a function value, combine it with direction/pull/polarity/debounce/output configuration bits, and write the appropriate per-GPIO register through the WM8994 core regmap.

## Dependencies

- This header has no includes and declares only preprocessor constants.
- It depends on WM8994 register-address definitions elsewhere to identify the concrete register for each GPIO.
- It depends on the WM8994 core regmap interface for actual register access.

## Integration Points

- WM8994 GPIO platform data can store default register values using these bit fields.
- The GPIO child driver uses these constants when configuring pins as Linux GPIOs or alternate hardware functions.
- Alternate functions integrate GPIO pins with IRQ output, audio clocks, lock indicators, microphone detection, thermal events, and write-sequencer status.
- IRQ-related GPIO functions connect to the core IRQ mapping defined in `core.h`.

## Risks

- Function selector values are hardware encodings; using a selector unsupported on a specific chip variant or pin can misroute the pin.
- Pull-up and pull-down bits can both be represented, so driver policy must avoid invalid electrical configurations.
- `WM8994_GPN_LVL` is a single level bit in the same register family as configuration fields; writes must preserve configuration while reading or changing output level.
- The maximum count is 11, while IRQ helper macros elsewhere use one-based GPIO numbering; conversions must be explicit.

## Test/Build Signals

- Build coverage comes from compiling WM8994 GPIO users and platform data users.
- Static validation should check GPIO defaults are masked with the defined fields and do not exceed `WM8994_GPIO_MAX`.
- Runtime validation should cover input, output, alternate function selection, pull configuration, debounce, polarity, and GPIO-backed interrupt behavior on supported hardware.
