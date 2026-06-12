# Research: sources/linux/arch/mips/cavium-octeon/executive/cvmx-helper-npi.c

## Purpose
Handles probing and enable-time quirks for the NPI packet interface used when Octeon exposes packet engines to an external PCI/NPI host.

## Important APIs/Data Structures
- `__cvmx_helper_npi_probe(int interface)`: decides whether the interface exposes four packet ports based on model and pass.
- `__cvmx_helper_npi_enable(int interface)`: applies per-port PIP settings needed before remote-host-controlled traffic starts.

## Control Flow
Probe is almost entirely compile-time/model gating. When `CVMX_PKO_QUEUES_PER_PORT_PCI > 0`, it returns four ports for CN38XX/CN58XX and for CN56XX/CN52XX only on pass 2 or later; otherwise it returns zero and disables the interface. Enable then conditionally disables PIP min/max length error checks on non-CN3XXX, non-CN58XX families by iterating the interface’s discovered ports and rewriting `CVMX_PIP_PRT_CFGX`. It leaves final enable ownership to the external host and returns success.

## Dependencies
Uses model-detection macros, helper IPD-port translation, `cvmx_helper_ports_on_interface()`, and PIP register definitions.

## Integration Points
The generic helper dispatcher calls this file for interfaces whose mode resolves to `CVMX_HELPER_INTERFACE_MODE_NPI`. PKO queue configuration elsewhere assumes the port count established here.

## Risks
Behavior is split between compile-time queue configuration and runtime model tests, so a misconfigured build can silently disable NPI. The code also assumes the remote host fully controls final enablement; if that contract is broken, the helper layer cannot recover.

## Test/Build Signals
Useful signals are the returned port count and the absence of PIP length errors on short or jumbo traffic once the host activates the interface. The file has no explicit debug prints or self-tests.
