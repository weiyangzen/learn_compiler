# Research: sources/linux/drivers/crypto/cavium/cpt/Makefile

## Purpose
- Declares how the CPT subtree is assembled into PF and VF kernel objects.

## Important APIs/Data Structures
- `obj-$(CONFIG_CAVIUM_CPT) += cptpf.o cptvf.o` builds both the physical-function and virtual-function modules from one user-facing config.
- `cptpf-objs := cptpf_main.o cptpf_mbox.o` groups PF probe/firmware logic with PF mailbox handling.
- `cptvf-objs := cptvf_main.o cptvf_reqmanager.o cptvf_mbox.o cptvf_algs.o` groups VF probe, request management, mailbox code, and crypto registration.

## Control Flow
- Build-time only: Kbuild composes the final module object lists from these declarations.

## Dependencies
- Consumes the `CONFIG_CAVIUM_CPT` symbol from the local Kconfig file.

## Integration Points
- Encodes the intended subsystem boundaries inside the CPT driver family: PF management is separate from VF runtime request handling.
- Also documents that the VF crypto API surface is inseparable from the VF PCI driver in this implementation.

## Risks
- PF and VF are always built together when `CONFIG_CAVIUM_CPT` is enabled, even if a deployment only needs one side.
- Any missing source file or unresolved symbol inside these object lists breaks the entire CPT build.

## Test/Build Signals
- Primary signal is successful creation of `cptpf.o` and `cptvf.o`.
- Link-time failures here immediately identify mismatches between source exports and the intended module composition.
