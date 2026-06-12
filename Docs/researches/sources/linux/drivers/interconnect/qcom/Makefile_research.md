# Research: sources/linux/drivers/interconnect/qcom/Makefile

## Purpose
This Makefile maps Qualcomm interconnect Kconfig symbols to common helper objects, RPMH BCM voter support, SoC-specific qnoc objects, and SMD RPM helper objects.

## Important APIs/Data Structures
`interconnect_qcom-y := icc-common.o` builds the common xlate helper. `icc-bcm-voter-objs := bcm-voter.o`, `qnoc-eliza-objs := eliza.o`, `qnoc-glymur-objs := glymur.o`, and `icc-smd-rpm-objs := smd-rpm.o icc-rpm.o icc-rpm-clocks.o` are the key composite objects in this subset.

## Control Flow
The build system includes composite objects based on `obj-$(CONFIG_...)` lines. RPMH SoC symbols build descriptor files and rely on selected common RPMH and BCM voter support. SMD RPM symbol builds the older RPM communication path and clock resource descriptors.

## Dependencies
Dependencies are declared in Kconfig; this file assumes those symbols are valid. Source files outside this work item, such as `icc-rpmh.c` and many SoC descriptors, are referenced but not researched here.

## Integration Points
`eliza.c` and `glymur.c` become `qnoc-eliza.o` and `qnoc-glymur.o`. `icc-rpm.c` and `icc-rpm-clocks.c` are linked with `smd-rpm.o` into `icc-smd-rpm.o`.

## Risks
The line `icc-rpmh-obj := icc-rpmh.o` appears singular rather than the usual `-objs` form, but the direct `obj-$(CONFIG_INTERCONNECT_QCOM_RPMH) += icc-rpmh.o` line still builds the file. Large SoC list maintenance risks include missing new symbols or stale object names.

## Test/Build Signals
Build configs enabling `INTERCONNECT_QCOM_ELIZA`, `INTERCONNECT_QCOM_GLYMUR`, `INTERCONNECT_QCOM_BCM_VOTER`, and `INTERCONNECT_QCOM_SMD_RPM` validate the listed objects and cross-object symbols.
