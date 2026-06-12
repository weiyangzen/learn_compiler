# Research: sources/linux/arch/mips/cavium-octeon/executive/cvmx-helper-util.c

## Purpose
Collects shared helper utilities for interface-mode stringification, RED/backpressure setup, GMX common configuration, and conversion between interface-local ports and IPD/PKO numbering.

## Important APIs/Data Structures
- `cvmx_helper_interface_mode_to_string()`: maps `cvmx_helper_interface_mode_t` to debug strings.
- `cvmx_helper_setup_red()` plus local `cvmx_helper_setup_red_queue()` program RED thresholds and per-queue probabilities.
- `__cvmx_helper_setup_gmx()` configures GMX TX/RX port counts, PKO GMX port mode, and TX threshold buffering.
- Port-mapping helpers: `cvmx_helper_get_ipd_port()`, `cvmx_helper_get_interface_num()`, and `cvmx_helper_get_interface_index_num()`.

## Control Flow
RED setup first disables page-count-based backpressure on every port of interfaces 0 and 1, programs all eight QoS queues with pass/drop marks and RED probability parameters, disables per-port RED shutoff logic, then globally enables RED ports with fixed average/probability delays. GMX setup writes TX port count unconditionally, conditionally writes RX port count for GMII-like interfaces, adjusts `CVMX_PKO_REG_GMX_PORT_MODE` on supported chips, and sets `CVMX_GMXX_TXX_THRESH` high enough to buffer traffic and reduce underruns. The numbering helpers implement fixed port ranges for interfaces 0 through 5.

## Dependencies
Uses helper mode detection, global configuration macros from `cvmx-config.h`, and CSR definitions for IPD, GMX, and PKO blocks.

## Integration Points
Almost every interface-specific helper file uses `__cvmx_helper_setup_gmx()` and the port translation helpers. RED setup is a global facility consumed by higher-level initialization policy.

## Risks
The interface/port numbering is hardcoded for legacy interface layouts and would need updates for any divergent hardware topology. RED setup currently assumes only interfaces 0 and 1 matter for backpressure loop setup. GMX configuration also depends on helper-mode decoding being correct before it runs.

## Test/Build Signals
Runtime signals include `cvmx_dprintf()` on illegal GMX port counts or invalid IPD port conversions. Practical validation comes from correct interface/port numbering, expected GMX thresholds, and packet dropping beginning around the configured RED thresholds.
