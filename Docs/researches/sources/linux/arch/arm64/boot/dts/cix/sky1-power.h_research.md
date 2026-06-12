# Research: sources/linux/arch/arm64/boot/dts/cix/sky1-power.h

## Purpose
This header defines symbolic power-domain IDs for the Cix Sky1 platform so DTS power-domain references can use stable names instead of raw integers.

## Important APIs/Data Structures
The API consists of `SKY1_PD_*` macros numbered from 0 through 21. The IDs cover audio, several PCIe and hub domains, multiple DPU domains, VPU top/core domains, NPU top/core domains, ISP0, and GPU. The comment indicates the values are also expected by a Rich OS flow, so the integer assignments are part of a cross-component ABI rather than an internal convenience only.

## Control Flow
Like other binding headers, it has no executable logic. DTS files include the macros inside `power-domains` properties, and runtime power-domain provider drivers later interpret the compiled integer IDs when devices attach to genpd domains.

## Dependencies
It depends on a Sky1 power-domain controller binding and on all consumers agreeing on the numbering. The explicit Rich OS note suggests firmware or another software stack may also consume the same numbering contract.

## Integration Points
Integration occurs wherever Sky1 device nodes declare their power dependencies. The IDs tie together DTS topology, Linux generic power domain registration, and possibly firmware-side power-control protocols if the numbering is shared.

## Risks
Shared numeric ABIs are hard to change safely. Renumbering or reusing an ID could break Linux power-domain attachment, firmware mediation, or both, and the failure mode may appear as a device that never powers up rather than a clear compile-time error.

## Test/Build Signals
Compile-time validation only confirms that macros exist. Stronger signals are successful device-domain attachment at boot and correct on/off sequencing for GPU, NPU, display, and media blocks on Sky1 hardware.
