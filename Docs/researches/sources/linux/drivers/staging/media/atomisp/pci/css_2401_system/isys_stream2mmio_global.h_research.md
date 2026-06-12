# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/isys_stream2mmio_global.h

## Purpose
Defines global Stream2MMIO configuration and per-instance SID limits for ISP2401.

## Important APIs/Data Structures
Defines `stream2mmio_cfg_t` with `bits_per_pixel` and `enable_blocking`, and declares `N_STREAM2MMIO_SID_PROCS`.

## Control Flow
No executable flow. Configuration values are consumed by Stream2MMIO setup code.

## Dependencies
Depends on `type_support.h` and Stream2MMIO id types from system headers.

## Integration Points
Used by Stream2MMIO private/local code and by IBUF controller stream command configuration.

## Risks
Bits-per-pixel must match decoded stream format; blocking mode affects pipeline backpressure and can hang if misused.

## Test/Build Signals
Build validates type symbols. Runtime signal is correct packet width and no unexpected Stream2MMIO stalls.
