# Research: sources/linux/drivers/scsi/esp_scsi.h

## Purpose

`esp_scsi.h` defines the generic ESP SCSI core hardware interface and shared state. It contains ESP register offsets, bit definitions, command/status/interrupt constants, chip revision identifiers, command private data, per-command/per-target/per-LUN state, front-end operation callbacks, the main `struct esp`, event constants, and exported APIs for ESP front-end drivers.

## Important APIs and Data Structures

The header declares `scsi_esp_template`, `scsi_esp_register`, `scsi_esp_unregister`, `scsi_esp_intr`, `scsi_esp_cmd`, and `esp_send_pio_cmd`.

Important data structures include `struct esp_cmd_priv` for SCSI command DMA progress, `struct esp_cmd_entry` for queued/active commands, `struct esp_lun_data` for per-LUN tag ownership, `struct esp_target_data` for negotiated sync/wide/disconnect settings, `struct esp_event_ent` for command/event logging, `struct esp_driver_ops` for front-end hardware methods, and `struct esp` for the complete controller state.

The header also defines register constants such as `ESP_TCLOW`, `ESP_CMD`, `ESP_STATUS`, `ESP_INTRPT`, `ESP_CFG1` through `ESP_CFG4`; command constants such as `ESP_CMD_SELA`, `ESP_CMD_TI`, `ESP_CMD_RS`; phase constants such as `ESP_DIP`, `ESP_DOP`, `ESP_MIP`; and software event constants such as `ESP_EVENT_DATA_IN`, `ESP_EVENT_STATUS`, and `ESP_EVENT_RESET`.

## Control Flow

The embedded comments document the expected front-end probe sequence: allocate a SCSI host using `scsi_esp_template`, fill host/ESP identity and operation fields, set capability flags, map registers and command DMA memory, register `scsi_esp_intr`, supply clock and bus properties, perform front-end setup, and call `scsi_esp_register`.

At runtime, front-end-specific code calls or wires into the exported APIs, while `esp_scsi.c` owns the command/event state machine using the definitions in this header. The `esp_driver_ops` callbacks form the control-flow boundary between generic SCSI protocol handling and platform-specific register/DMA access.

## Dependencies

This header depends on Linux SCSI, DMA, completion, list, MMIO, and IRQ types being available to includers. It is designed for inclusion by `esp_scsi.c` and ESP front-end drivers.

Hardware dependencies are encoded as register maps and bit fields for ESP100, ESP100A, ESP236, FAS236, PCSCSI, FSC, FAS100A, FAST, and FASHME-class chips.

## Integration Points

`struct esp_driver_ops` is the key integration contract for front-end drivers. It requires register access, interrupt-pending detection, DMA reset/drain/invalidate, DMA command submission, DMA error reporting, and optionally DMA length limiting.

The exported SCSI host template and registration functions integrate front-end drivers with the generic ESP core and the Linux SCSI mid-layer. `struct esp_target_data` integrates with SPI transport negotiation by storing ESP register values and desired negotiation goals per target.

## Risks

The register and bit definitions include aliases where the same offset has different read/write or chip-specific meanings. Front-end and core code must use the right constant for the active chip revision and access direction.

`ESP_MAX_TARGET`, `ESP_MAX_LUN`, and `ESP_MAX_TAG` establish fixed-size arrays in `struct esp`; front-ends and SCSI host limits must stay within those bounds.

The main `struct esp` contains fields updated in interrupt context, SCSI EH context, and queuecommand context. Correct locking is required by the implementation around the host lock and per-device state.

The front-end probe checklist in comments is order-sensitive. Calling `scsi_esp_register` before operations, clocks, IDs, DMA buffers, or IRQ setup are ready can make the generic core program invalid hardware state.

## Test and Build Signals

Build signals include successful inclusion by `esp_scsi.c` and front-end drivers, no structure layout or prototype mismatches, and valid exported declarations for modular builds.

Runtime signals include correct chip revision setup, valid register access through `esp_driver_ops`, stable per-target negotiation state, bounded LUN/tag usage, populated event logs during command execution, and successful command submission through the exported SCSI host template.
