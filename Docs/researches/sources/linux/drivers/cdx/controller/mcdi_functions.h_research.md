# Research: sources/linux/drivers/cdx/controller/mcdi_functions.h

## Purpose
This header declares the typed CDX MCDI helper functions used by the controller implementation. It is the public interface between generic controller logic and protocol-specific command wrappers.

## Important APIs/data structures
- Declarations for bus enumeration, device enumeration, device config fetch, bus enable/disable, MSI write, reset, bus-master enable, and MSI enable helpers.
- Uses `struct cdx_mcdi` and `struct cdx_dev_params`.

## Control flow
- Callers include this header to issue structured firmware operations without dealing directly with raw MCDI command buffer formats.
- `cdx_controller.c` is the primary caller in this subset.

## Dependencies
- Includes `<linux/cdx/mcdi.h>`, `mcdid.h`, and `../cdx.h`.
- Tied to the request/response formats in `mc_cdx_pcol.h`.

## Integration points
- Defines the boundary between generic enumeration/configuration policy and command encoding details.
- Keeps the controller probe/scan code readable by hiding raw buffer assembly behind named helpers.

## Risks
- The header surface is narrow but tightly coupled to current protocol semantics; adding new controller operations means extending this interface and its protocol dependencies.
- Type safety is limited to C prototypes; the correctness of populated `cdx_dev_params` remains a runtime concern.

## Test/build signals
- Compile success between this header and `mcdi_functions.c` is the direct build signal.
- Any signature drift is caught quickly at compile time in `cdx_controller.c`.
