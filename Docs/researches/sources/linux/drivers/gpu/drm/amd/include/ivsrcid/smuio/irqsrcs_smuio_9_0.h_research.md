# Research: sources/linux/drivers/gpu/drm/amd/include/ivsrcid/smuio/irqsrcs_smuio_9_0.h

## Purpose
This header maps a SMUIO 9.0 interrupt source name to its numeric source ID. It provides a named constant for the GPIO19 interrupt used by the AMDGPU SMUIO interrupt-vector ID layer.

## Important APIs/Data Structures
The only exported API is `SMUIO_9_0__SRCID__SMUIO_GPIO19`, defined as source ID `83`. There are no structs, enums, functions, or inline helpers.

## Control Flow
The header has no runtime flow. Driver interrupt code can include it and compare an interrupt vector's source ID to the GPIO19 definition when routing SMUIO-originated events.

## Dependencies
The file is self-contained, with only the `__IRQSRCS_SMUIO_9_0_H__` include guard.

## Integration Points
The macro integrates with SMUIO interrupt registration and any platform path that treats GPIO19 as a signal source. Since the file names only one source, consumers should not infer broader SMUIO interrupt coverage from it.

## Risks
The main risk is numeric mismatch with the hardware interrupt table. Another risk is assuming this header describes all SMUIO 9.0 interrupts; it only documents GPIO19.

## Test/Build Signals
Compile tests only prove the macro is available. Useful runtime signals are interrupt decode traces or platform tests that trigger GPIO19 and verify source ID `83` is handled as a SMUIO event.
