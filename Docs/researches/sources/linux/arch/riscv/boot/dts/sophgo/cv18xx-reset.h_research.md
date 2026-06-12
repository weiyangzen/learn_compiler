# Research: sources/linux/arch/riscv/boot/dts/sophgo/cv18xx-reset.h

## Purpose
This header provides DT binding constants for reset lines on Sophgo CV18xx-class SoCs.

## Important APIs/data structures
It is a flat numeric namespace of `RST_*` macros covering media engines, storage, UART/I2C/PWM/SPI/GPIO peripherals, timers, watchdogs, audio blocks, Ethernet PHYs, and CPU/core/system reset domains, including high-numbered autoclear and CPU-system resets.

## Control flow
There is no runtime control flow. Device tree sources include this header so reset-controller phandles can use symbolic IDs instead of raw integers.

## Dependencies
It depends only on the device-tree preprocessor/include mechanism and on reset-controller drivers using the same numbering contract.

## Integration points
Sophgo DTS files reference these constants in reset specifiers. Reset controller drivers and bindings documentation must agree on the numeric layout defined here.

## Risks
This kind of binding header is ABI-like. Renumbering or reusing IDs breaks existing DTS consumers, potentially wiring devices to the wrong reset lines with no compile-time detection beyond syntax.

## Test/build signals
Signals include successful DTS preprocessing/compilation and runtime confirmation that peripherals reset correctly on CV18xx systems.
