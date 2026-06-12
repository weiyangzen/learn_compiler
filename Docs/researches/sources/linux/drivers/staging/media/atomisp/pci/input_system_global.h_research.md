# Research: sources/linux/drivers/staging/media/atomisp/pci/input_system_global.h

## Purpose
This header defines shared input-system port IDs and includes platform-specific global definitions.

## Important APIs/Data Structures
The top-level enum names MIPI ports, receiver IDs, and input buffer-controller IDs. It then includes both ISP2401 and ISP2400 global headers.

## Control Flow
No code executes. It centralizes global identifiers and lets platform-specific headers extend the input-system namespace.

## Dependencies
It depends on `isp2401_input_system_global.h` and `isp2400_input_system_global.h`.

## Integration Points
Input-system local/private/public layers use these IDs when building CSI RX configuration and routing stream inputs to hardware ports.

## Risks
Including both platform variants can hide symbol collisions if platform headers define overlapping names differently. Enum values are hardware-facing and must remain synchronized with lower-level register code.

## Test/Build Signals
Build validates that both platform headers coexist. Runtime validation comes from correct port selection on ISP2400 and ISP2401 systems.
