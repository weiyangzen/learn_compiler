# Research: sources/linux/drivers/pinctrl/sophgo/pinctrl-cv18xx.h

## Purpose

This header defines the shared data contract for Sophgo CV18xx-style pinctrl drivers. It describes how SoC table files encode pin identity, power domain, IO type, mux register metadata, optional secondary muxing, and pin configuration registers.

## Important APIs/Data Structures

The key structures are `struct cv1800_pinmux`, `struct cv1800_pinmux2`, `struct cv1800_pinconf`, and `struct cv1800_pin`. `struct cv1800_pin` embeds `struct sophgo_pin`, so generic Sophgo code can locate SoC-specific data through `sophgo_to_cv1800_pin`. The enum `cv1800_pin_io_type` distinguishes 1.8 V-only, 1.8/3.3 V, audio, and Ethernet pins. Flags include `CV1800_PIN_HAVE_MUX2` and `CV1800_PIN_IO_TYPE`; `CV1800_PIN_FLAG_IO_TYPE` encodes the IO type. Macros `CV1800_FUNC_PIN`, `CV1800_GENERAL_PIN`, and `CV1800_GENERATE_PIN_MUX2` initialize table rows.

## Control Flow

The header itself has no runtime flow, but its fields drive runtime behavior in `pinctrl-cv18xx.c`. DT-encoded mux values are checked against `mux.max` and optionally `mux2.max`; `power_domain` indexes the per-domain voltage state; `conf.area` and `conf.offset` identify the MMIO register used for pinconf operations. The exported operation tables are referenced by SoC files when building `struct sophgo_pinctrl_data`.

## Dependencies

It depends on Linux bitfield helpers, pinctrl and pinconf declarations, and `pinctrl-sophgo.h`. The `PIN_POWER_STATE_1V8` and `PIN_POWER_STATE_3V3` constants align with DT `power-source` values consumed by the shared CV18xx implementation.

## Integration Points

SoC-specific files such as CV1812H, SG2000, and SG2002 use these macros to construct `cv1800_pin` arrays. The common Sophgo layer sees only the embedded `struct sophgo_pin` and the `pinsize`, while CV18xx-specific ops recover the full object through `container_of`.

## Risks

Because table rows are static initializers, field ordering and macro argument order are important. Incorrect IO type flags can make voltage conversion or pinconf support wrong. Incorrect `mux.max` or `mux2.pfunc` values can either reject valid DTS entries or allow invalid hardware programming. The header assumes consumers keep the `pindata` array sorted by embedded pin ID for common bsearch lookup.

## Test/Build Signals

Build signals include clean compilation of every SoC file using these macros and exported externs. Runtime evidence comes indirectly from successful probe, correct pin lookup, DT group validation, and debug output showing expected power domains, IO types, mux registers, and config registers.
