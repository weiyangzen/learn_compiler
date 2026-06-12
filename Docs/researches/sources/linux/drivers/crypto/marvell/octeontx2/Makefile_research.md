# Research: sources/linux/drivers/crypto/marvell/octeontx2/Makefile

## Purpose
Defines the Kbuild composition for the OcteonTX2/CN10K CPT driver family. It splits the code into shared common infrastructure, PF management, and VF runtime objects and adds the AF include path required by the mailbox and RVU interfaces.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_OCTEONTX2_CPT)` builds `rvu_cptcommon.o`, `rvu_cptpf.o`, and `rvu_cptvf.o`.
- `rvu_cptcommon-objs` includes `cn10k_cpt.o`, `otx2_cptlf.o`, and `otx2_cpt_mbox_common.o`.
- `rvu_cptpf-objs` includes PF main, mailbox, ucode, and devlink support.
- `rvu_cptvf-objs` includes VF main, mailbox, request manager, and algorithms.
- `ccflags-y` injects the AF header search path used by CPT mailbox/RVU code.

## Control Flow
- Kbuild decides whether the entire CPT driver family is built from the config option.
- The object groupings define the runtime architectural split: common hardware helpers, PF control-plane code, and VF data-plane code.

## Dependencies
- Depends on Kbuild and on the AF networking driver headers referenced by `ccflags-y`.
- Successful linking requires all common, PF, and VF object lists to stay synchronized with exported symbols.

## Integration Points
- This is the build-time bridge from the CPT sources to the wider OcteonTX2 RVU/AF ecosystem.
- The added include path shows that CPT code directly consumes AF mailbox and RVU declarations.

## Risks
- Mis-grouping an object can turn a runtime shared symbol into a link failure or create hidden coupling between PF/VF objects.
- The extra include path creates a compile-time dependency on another driver subtree.

## Test/Build Signals
- Primary signal is a successful kernel build with `CONFIG_CRYPTO_DEV_OCTEONTX2_CPT` enabled.
- Secondary signal is successful module/object generation for the common, PF, and VF components.
