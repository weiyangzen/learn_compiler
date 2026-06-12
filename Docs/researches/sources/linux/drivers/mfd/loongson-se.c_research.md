# Research: sources/linux/drivers/mfd/loongson-se.c

## Purpose
This platform MFD driver manages the Loongson Security Engine controller. It allocates shared DMA memory, initializes the controller and per-engine command buffers, handles controller/engine interrupts, and registers RNG and TPM child devices.

## Important APIs/Data Structures
`struct loongson_se` stores MMIO base, spinlock, controller completion, coherent DMA buffer, engine init mutex, and engine array. `struct loongson_se_controller_cmd` is the register command payload. Exported APIs are `loongson_se_init_engine()` and `loongson_se_send_engine_cmd()`.

## Control Flow
Probe allocates controller state, reads `dmam_size`, allocates coherent DMA memory, maps MMIO, enables interrupts, requests all platform IRQs, sends controller start and DMA setup commands, and registers child cells. Engine initialization divides DMA memory, assigns data and command buffers, sends a controller command to publish the engine command buffer, and returns the initialized engine. Command sending notifies the controller through interrupt-set registers and waits for completions from the IRQ handler.

## Dependencies
It depends on ACPI platform enumeration, coherent DMA allocation, MMIO polling, interrupt handling, completions, spinlocks, mutexes, MFD core, and Loongson SE register definitions.

## Integration Points
It matches ACPI ID `LOON0011` and creates `loongson-rng` and `tpm_loongson` child devices. Children call exported engine APIs to initialize and execute engine commands.

## Risks
The DMA memory size comes from firmware and is divided equally among all engines; too small a region can break command/data layout. Probe logs IRQ request errors but continues through the loop, so missing IRQs may surface later as command timeouts.

## Test/Build Signals
Runtime signals include successful `dmam_size` property read, controller start/DMA command completion, child registration, and child engine commands completing through interrupts rather than poll timeouts.
