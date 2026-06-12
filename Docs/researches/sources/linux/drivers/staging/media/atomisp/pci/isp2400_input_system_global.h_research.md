# Research: sources/linux/drivers/staging/media/atomisp/pci/isp2400_input_system_global.h

## Purpose
Defines global ISP2400 input-system constants, enums, and configuration structures for source selection, CSI buffering, and synthetic inputs.

## Important APIs/Data Structures
Key constants include `N_CSI_PORTS`, `N_CHANNELS`, and `IB_CAPACITY_IN_WORDS`. Enums cover MIPI lane config, input source, routing connection, multiplexing, sink, buffering mode, and config flags. Structs include input-system, sync generator, TPG, PRBS, GP FIFO, IB buffer, and CSI configuration.

## Control Flow
No executable flow. These are configuration records consumed by input-system setup code.

## Dependencies
Includes `type_support.h` for fixed-width types.

## Integration Points
Included by 2400 local/public/private input-system code and channel configuration APIs.

## Risks
Configuration flags encode set/blocked/required/conflict state and must be handled consistently. IB capacity and region counts affect SRAM/XMEM buffering correctness.

## Test/Build Signals
Compile validates type definitions. Integration tests should cover sensor, FIFO, PRBS, and memory buffering modes.
