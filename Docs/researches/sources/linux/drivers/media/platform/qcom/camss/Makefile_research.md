# Research: sources/linux/drivers/media/platform/qcom/camss/Makefile

## Purpose

This Makefile defines the object composition of the Qualcomm CAMSS driver and connects it to `CONFIG_VIDEO_QCOM_CAMSS`.

## Important APIs/Data Structures

- `qcom-camss-objs` aggregates core CAMSS, CSID, CSIPHY, ISPIF, VFE, VBIF, video, and format objects.
- The listed CSID objects include legacy versions (`4-1`, `4-7`, `340`, `680`) and generic generation implementations (`gen2`, `gen3`).
- `obj-$(CONFIG_VIDEO_QCOM_CAMSS) += qcom-camss.o` builds the aggregate when the Kconfig symbol is enabled.

## Control Flow

- Kbuild compiles every object in `qcom-camss-objs` into the single composite `qcom-camss.o`.
- The final object is built in or as a module according to `CONFIG_VIDEO_QCOM_CAMSS`.

## Dependencies

- Depends on all listed source files being present and mutually compatible.
- Depends on Kconfig-selected media, V4L2, vb2, and fwnode support from `camss/Kconfig`.

## Integration Points

- Pulls the CSID files in this work item into the same driver binary as CAMSS core and VFE/CSIPHY support.
- Version-specific operation tables exported by individual CSID/CSIPHY files are resolved inside this aggregate object.

## Risks

- Since all generation-specific objects are always part of the aggregate, compile errors in any one hardware variant break the CAMSS build even if a specific SoC does not use that path.
- Object ordering generally should not matter, but missing symbols or mismatched extern declarations in headers will surface at link time.

## Test/Build Signals

- `CONFIG_VIDEO_QCOM_CAMSS=m` should produce a loadable `qcom-camss.ko`; `=y` should link it into the kernel image.
- Build coverage should include every object listed here, including CSID gen1/gen2/gen3 and both CSIPHY implementations.
