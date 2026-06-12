# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_dc.h

## Purpose
This header defines the tiny common API for compression/decompression request-template construction.

## Important APIs/Data Structures
Important data is `enum adf_dc_algo`, and the important API is `qat_comp_build_ctx()`.

## Control Flow
There is no runtime flow in the header. It simply standardizes the algorithm names and the helper used to ask family `dc_ops` for hardware-specific compression blocks.

## Dependencies
It depends only on the common device forward declaration and is consumed by compression and family hw-data code.

## Integration Points
It is the interface between algorithm-agnostic common request framing and family-specific compression hardware programming.

## Risks
The main risk is enum drift or unsupported algorithms across families, because the common wrapper depends on each family to reject what it cannot build.

## Test/Build Signals
Signals are successful inclusion and symbol resolution. There are no tests in the header.
