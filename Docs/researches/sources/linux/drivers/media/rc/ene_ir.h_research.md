# Research: sources/linux/drivers/media/rc/ene_ir.h

## Purpose
This header contains the ENE CIR register map, bit definitions, debug macros, hardware revision constants, and the private state structure used by `ene_ir.c`.

## Important APIs/Data Structures
`struct ene_device` stores PNP/rc-core pointers, I/O base and IRQ, hardware feature flags, PLL/sample-buffer data, RX/TX runtime state, TX completion/timer objects, carrier/transmitter settings, and RX mode flags. Register constants cover indexed I/O access, firmware sample buffers, IRQ registers, CIR config/data registers, carrier detection, TX modulation, hardware revision registers, and wake-related firmware bits.

## Control Flow
The header itself has no runtime flow. It defines the state and symbolic register contract consumed by probe, RX setup, ISR, TX, power management, and wake paths in `ene_ir.c`.

## Dependencies
It depends on `linux/spinlock.h` and on rc-core/PNP types included by the implementation. The declarations assume indexed port I/O semantics.

## Integration Points
The register map is the integration point between the ENE hardware/firmware and the rc-core raw IR driver. Forward declarations allow IRQ status and RX pointer helpers to be shared within the implementation.

## Risks
Incorrect register constants or bit masks can cause hardware misconfiguration, missed interrupts, invalid sample decoding, or broken wake/TX behavior. `struct ene_device` mixes lock-protected and callback-facing state, so layout and ownership are important.

## Test/Build Signals
Compile success of `ene_ir.c` is the primary build signal. Runtime validation comes from hardware detection logs, RX sample processing, optional TX support, and working suspend/wake paths.
