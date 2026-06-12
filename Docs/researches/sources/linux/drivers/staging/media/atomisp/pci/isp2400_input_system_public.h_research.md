# Research: sources/linux/drivers/staging/media/atomisp/pci/isp2400_input_system_public.h

## Purpose
Declares the public ISP2400 input-system and receiver control API.

## Important APIs/Data Structures
APIs cover receiver compression, port enable/query, IRQ enable/status/clear, raw register access, configuration reset/commit, and channel configuration for FIFO, SRAM, XMEM, PRBS, and GPFIFO paths.

## Control Flow
No executable flow. The API suggests a setup sequence: reset configuration, configure one or more channels/source paths, then commit to hardware.

## Dependencies
Includes `type_support.h` and relies on many input-system types from global/local headers and generated definitions.

## Integration Points
Called by higher-level stream setup code to route CSI or synthetic data into ISP, SP, memory, or acquisition paths.

## Risks
Most functions return `input_system_err_t`, so callers must propagate configuration conflicts. Register access APIs expose low-level writes and can bypass validation.

## Test/Build Signals
Compile/link validates implementation availability. Hardware tests should cover each channel config mode and IRQ error reporting.
