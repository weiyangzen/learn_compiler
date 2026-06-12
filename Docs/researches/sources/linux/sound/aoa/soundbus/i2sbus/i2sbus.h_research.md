# Research: sources/linux/sound/aoa/soundbus/i2sbus/i2sbus.h

## Purpose
`i2sbus.h` is the private header for the Apple AOA I2S bus driver. It defines shared runtime structures and cross-file prototypes used by the core, PCM, interrupt, and control portions of the driver.

## Important APIs/Data Structures
- `struct i2sbus_control` stores the per-macio-controller list of I2S bus devices and the macio chip pointer.
- `struct dbdma_command_mem` tracks coherent DBDMA ring allocation, aligned command base, bus address, size, and `running`/`stopping` state bits.
- `struct pcm_info` stores per-direction ALSA substream state, DBDMA ring/registers, current period, frame accounting, and optional stop completion.
- `struct i2sbus_dev` embeds `struct soundbus_dev` and adds macio/control pointers, interface registers, resources, IRQs, playback/capture state, shared format/rate, PMF functions, and locks.
- `aoa_resource_i2smmio`, `aoa_resource_txdbdma`, and `aoa_resource_rxdbdma` index the three hardware resources.
- Prototypes export codec attach/detach, TX/RX IRQ handlers, PM prepare/wait helpers, and control-layer operations.

## Control Flow
This header does not execute code directly. It establishes the object model used at probe time, stream runtime, interrupt handling, and codec integration. `core.c` fills `i2sbus_dev`; `pcm.c` mutates `pcm_info`, DBDMA state, format, and rate; the control layer owns the PMF-related fields.

## Dependencies
- Linux interrupt, spinlock, mutex, and completion primitives.
- ALSA PCM types.
- PowerMac feature and DBDMA definitions.
- Local `interface.h` register definitions and generic `soundbus.h` contracts.

## Integration Points
- `soundbus_dev_to_i2sbus_dev()` lets generic soundbus callbacks recover the provider-private structure.
- Codec drivers interact indirectly through `soundbus_dev.attach_codec`, backed by `i2sbus_attach_codec()`.
- PM and control files rely on the shared `i2sbus_dev` lock split: `low_lock` for IRQ-level state and `lock` for high-level PCM configuration.

## Risks
- `format` and `rate` are shared between playback and capture; mixed duplex formats are intentionally unsupported.
- `dbdma_command_mem` state bits are touched from trigger, interrupt, and wait paths, so lock discipline is critical.
- The structure exposes many fields across compilation units, making invariants informal.

## Test/Build Signals
- Header consistency is checked by building the I2S core, PCM, and control objects together.
- Locking problems tend to surface as stop timeouts, period accounting issues, or PM suspend hangs.
- Sparse/build checks should verify `__iomem` access sites in users of the register pointers.
