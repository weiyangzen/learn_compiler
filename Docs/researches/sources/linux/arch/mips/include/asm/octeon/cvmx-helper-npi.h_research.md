# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-helper-npi.h

## Purpose
Declares helper-layer support for the NPI interface. The header provides the NPI-specific probe and enable hooks that plug into the generic Octeon helper state machine.

## Important APIs/Data Structures
- `__cvmx_helper_npi_probe(int interface)` determines whether the target interface should be treated as NPI and how many ports it exposes.
- `__cvmx_helper_npi_enumerate` is a macro alias to the probe routine, indicating that discovery and enumeration are the same operation for NPI.
- `__cvmx_helper_npi_enable(int interface)` performs the medium-specific activation.

## Control Flow
Generic helper code probes an interface, and if the detected mode is NPI, it can reuse the same routine for enumeration through the macro alias. Bring-up then proceeds through the NPI enable callback while the common packet path is in the pre-PKO state described by the helper framework.

## Dependencies
- Has no local includes and is meant to be consumed through `cvmx-helper.h`.
- Relies on a matching implementation to interpret interface numbering and program NPI registers.
- Assumes the generic helper framework coordinates IPD and PKO ordering.

## Integration Points
- Participates in the main `cvmx_helper_interface_probe`, `cvmx_helper_interface_enumerate`, and enable dispatch paths.
- Encapsulates NPI-specific handling so the central helper layer can stay mode-driven.

## Risks
- The probe/enumerate alias makes the contract compact, but it also means any side effects in probe automatically become part of enumeration semantics.
- NPI often interfaces with non-Ethernet paths, so port assumptions copied from MAC-based helpers may be invalid here.

## Test/Build Signals
- Prototype mismatches are the primary build-time signal.
- Runtime confirmation comes from interface detection, correct port count, and successful NPI path activation during packet-I/O initialization.
