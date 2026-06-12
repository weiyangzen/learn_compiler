# Research: sources/linux/arch/mips/cavium-octeon/executive/cvmx-helper-xaui.c

## Purpose
Supports XAUI interface enumeration, bring-up, virtual-port mapping for HiGig2, link-state inspection, and recovery when the XAUI link drops.

## Important APIs/Data Structures
- `__cvmx_helper_xaui_enumerate()`, `__cvmx_helper_xaui_probe()`, and `__cvmx_helper_xaui_enable()` are the main setup hooks.
- `__cvmx_helper_xaui_link_get()` and `__cvmx_helper_xaui_link_set()` implement helper-layer link semantics.
- Uses PKO iport pointer programming for HiGig2 virtual ports and extensive PCSXX/GMXX CSR programming.

## Control Flow
Enumeration reads `CVMX_GMXX_HG2_CONTROL(interface)` and returns either 16 logical ports for HiGig2 or one normal XAUI port. Probe force-enables GMX for GMX-700 errata, configures GMX for one port, then repoints all 16 PKO logical ports at the same XAUI hardware endpoint so HiGig2 can use per-port backpressure. Enable optionally writes PKND on newer chips, disables GMX receive via PCSXX `gmxeno`, temporarily disables interrupts, configures XAUI TX reconciliation, optionally issues a PCS reset except on problematic CN66XX/CN68XX revisions, waits for alignment and RX readiness, programs GMX slot/burst timing, clears error state, waits for receive-link and fault-free status, restores interrupt masks, and finally re-enables reception and GMX. Link-get reports 10 Gbps full duplex only when TX, RX, and PCS receive-link status are all healthy; otherwise it disables interrupts. Link-set is effectively a recovery hook that reruns full enable when the caller wants the link up but the hardware is unhealthy.

## Dependencies
Relies on helper port numbering, HiGig2/PKO register definitions, PCSXX/GMXX CSR definitions, and interrupt-enable helper routines.

## Integration Points
Dispatched by the generic helper framework for XAUI-mode interfaces. PKO and backpressure behavior depend on the special iport remapping performed during probe.

## Risks
The bring-up sequence is tightly ordered and highly model-specific. Reset is deliberately skipped on some revisions because it can hang the chip. Link-get’s decision to disable interrupts on failure means external recovery must notice and call back into link-set or re-enable logic.

## Test/Build Signals
Clear runtime signals are the many timeout return points during reset, alignment, idle, and receive-link waits. Successful operation should present either one or sixteen logical ports depending on HiGig2 mode and a stable 10 Gbps link status.
