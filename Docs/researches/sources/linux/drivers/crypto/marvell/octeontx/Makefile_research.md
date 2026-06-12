# Research: sources/linux/drivers/crypto/marvell/octeontx/Makefile

## Purpose
Declares how the OcteonTX CPT driver is built in the kernel tree. It splits the feature into a PF module object and a VF module object and defines which source files are linked into each.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_OCTEONTX_CPT)` controls whether the driver objects are built.
- `octeontx-cpt-objs` lists PF-side objects: `otx_cptpf_main.o`, `otx_cptpf_mbox.o`, and `otx_cptpf_ucode.o`.
- `octeontx-cptvf-objs` lists VF-side objects: `otx_cptvf_main.o`, `otx_cptvf_mbox.o`, `otx_cptvf_reqmgr.o`, and `otx_cptvf_algs.o`.

## Control Flow
- Kbuild evaluates `CONFIG_CRYPTO_DEV_OCTEONTX_CPT`.
- When enabled, it emits two composite driver objects, one for PF management and one for VF crypto operations.
- Source-level control flow then follows the PF/VF split encoded here.

## Dependencies
- Depends on the Kbuild system and on all listed object files compiling successfully.
- Implicitly depends on PCI, crypto, firmware, and mailbox code used by those object files.

## Integration Points
- This file is the build-time integration point that connects the OcteonTX CPT sources to the kernel crypto driver configuration.
- The PF/VF separation here mirrors the runtime SR-IOV architecture implemented by the driver sources.

## Risks
- If object lists drift from the source set, features can silently disappear from a build or fail at link time.
- The split into PF and VF composite objects means symbol ownership must remain consistent across those boundaries.

## Test/Build Signals
- Primary signal is whether enabling `CONFIG_CRYPTO_DEV_OCTEONTX_CPT` produces both composite objects without unresolved symbols.
- Secondary runtime signal is whether both PF and VF probe paths are available after module load.
