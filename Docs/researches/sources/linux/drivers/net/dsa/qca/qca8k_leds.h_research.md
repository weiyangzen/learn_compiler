# Research: sources/linux/drivers/net/dsa/qca/qca8k_leds.h

## Purpose
This header provides the conditional LED setup interface for the QCA8K driver. It lets the main switch setup call `qca8k_setup_led_ctrl()` regardless of whether LED support is compiled.

## Important APIs/Data Structures
- `qca8k_setup_led_ctrl(struct qca8k_priv *priv)` is declared when `CONFIG_NET_DSA_QCA8K_LEDS_SUPPORT` is enabled.
- A static inline no-op implementation returns `0` when LED support is disabled.
- The only required type is `struct qca8k_priv`, supplied by including `qca8k.h` before this header in the C files.

## Control Flow
There is no standalone runtime flow. At compile time, the preprocessor selects either the real function declaration or the no-op helper. At runtime, `qca8k_setup()` can call the same symbol-like interface and either initialize LEDs or continue without LED work.

## Dependencies
- `CONFIG_NET_DSA_QCA8K_LEDS_SUPPORT` from the local Kconfig.
- The real implementation in `qca8k-leds.c` when LED support is enabled.
- QCA8K private state defined in `qca8k.h`.

## Integration Points
- Included by `qca8k-8xxx.c` so switch setup can initialize LED controls.
- Included by `qca8k-leds.c` for its own exported function declaration.
- The Makefile conditionally links `qca8k-leds.o` under the same config symbol.

## Risks
- The config guard must remain aligned with Kconfig and Makefile logic or builds can either miss the implementation or compile unused LED code.
- The inline no-op hides LED absence intentionally; callers should not treat a zero return as proof that LEDs were registered.
- Prototype changes must be reflected in both the real implementation and the fallback.

## Test/Build Signals
- LED-disabled QCA8K builds should compile and call the inline no-op without unresolved symbols.
- LED-enabled builds should link against `qca8k-leds.o`.
- Runtime signal: LED-disabled systems should still complete QCA8K switch setup normally.
