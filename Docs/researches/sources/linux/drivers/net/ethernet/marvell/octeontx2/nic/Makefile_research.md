# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/Makefile

## Purpose

This Makefile wires the OcteonTX2 RVU NIC, VF, representor, PTP, MACsec, IPsec, DCB, QoS, XSK, and CN10K/CN20K support objects into the Linux kernel build. It determines which objects are compiled into `rvu_nicpf.o`, `rvu_nicvf.o`, and `rvu_rep.o` based on Kconfig symbols.

## Important APIs/Data Structures

- `obj-$(CONFIG_OCTEONTX2_PF)` builds `rvu_nicpf.o` and `otx2_ptp.o` for PF support.
- `obj-$(CONFIG_OCTEONTX2_VF)` builds `rvu_nicvf.o` and `otx2_ptp.o` for VF support.
- `obj-$(CONFIG_RVU_ESWITCH)` builds `rvu_rep.o` for representor/eswitch netdev support.
- `rvu_nicpf-y` lists the core PF object set, including `otx2_common.o`, `cn10k.o`, `cn20k.o`, TC, devlink, QoS, and XSK support.
- Conditional additions compile `otx2_dcbnl.o`, `cn10k_macsec.o`, and `cn10k_ipsec.o` for `CONFIG_DCB`, `CONFIG_MACSEC`, and `CONFIG_XFRM_OFFLOAD`.
- `ccflags-y` adds the AF directory include path so NIC files can include shared mailbox and AF headers.

## Control Flow

There is no runtime control flow. Build control flow is Kbuild-driven: enabled Kconfig symbols select top-level objects, `*-y` variables aggregate implementation files into composite objects, and conditional `*-$(CONFIG_...)` appends optional feature objects.

## Dependencies

- Depends on Linux Kbuild and Kconfig symbols for the OcteonTX2 PF/VF and optional features.
- Depends on AF headers through the include path `drivers/net/ethernet/marvell/octeontx2/af`.
- Depends on the listed C files exporting or providing expected symbols to the composite objects.

## Integration Points

- PF builds include both generic OTX2 and silicon-specific CN10K/CN20K support.
- VF builds are intentionally small and center on `otx2_vf.o`.
- Representor support is separated into `rvu_rep.o` in the NIC directory, distinct from AF-side `rvu_rep.c`.
- Optional MACsec/IPsec objects integrate only when their kernel subsystems are enabled.

## Risks

- Adding source files without updating this Makefile leaves code unbuilt.
- Optional feature calls must have stubs or conditional guards when their object is not compiled.
- Building `otx2_ptp.o` for both PF and VF configurations can produce duplicate linkage only if Kbuild aggregation is changed incorrectly.
- Include path reliance means AF/NIC header ownership must stay compatible.

## Test/Build Signals

- Build signal: `CONFIG_OCTEONTX2_PF=m/y` links `rvu_nicpf` with all listed core objects; optional configs add their corresponding object files.
- Runtime signal: PF, VF, representor, MACsec, IPsec, DCB, and CN20K behavior appear only when the relevant build options were selected.
- Failure signal: unresolved symbols for optional feature hooks usually indicate a Makefile/Kconfig/stub mismatch.
