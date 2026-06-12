# Research: sources/linux/drivers/s390/net/Makefile

## Purpose
This Makefile maps S/390 network Kconfig symbols to built objects and module composition.

## Important APIs/Data Structures
Object composition variables include `ctcm-y`, `qeth-y`, `qeth_l2-y`, `qeth_l3-y`, and `ism-y`. Conditional object rules include `obj-$(CONFIG_CTCM)`, `obj-$(CONFIG_SMSGIUCV)`, `obj-$(CONFIG_SMSGIUCV_EVENT)`, `obj-$(CONFIG_QETH)`, `obj-$(CONFIG_QETH_L2)`, `obj-$(CONFIG_QETH_L3)`, and `obj-$(CONFIG_ISM)`.

## Control Flow
There is no runtime control flow. Kbuild expands the variables based on `.config`: for example, `CONFIG_CTCM` builds `ctcm.o` from the listed component objects and also includes `fsm.o`; `CONFIG_QETH` builds the core qeth object; layer options build separate qeth layer modules.

## Dependencies
The file depends on Kbuild syntax and Kconfig symbols defined in the nearby Kconfig fragment. It references source objects such as `ctcm_dbug.o`, `qeth_core_main.o`, `qeth_l2_main.o`, and `ism_drv.o`.

## Integration Points
This is the build integration point for `ctcm_dbug.c` in the listed files: `ctcm_dbug.o` is part of `ctcm-y` when `CONFIG_CTCM` is enabled. It also connects SMSGIUCV, QETH, and ISM driver families to the S/390 network build.

## Risks
Missing component objects or mismatched Kconfig names would cause build failures. Because several modules are aggregates, link failures can occur if one component expects symbols from another omitted object.

## Test/Build Signals
Build output should include `ctcm.o`, `fsm.o`, `smsgiucv.o`, `smsgiucv_app.o`, `qeth.o`, `qeth_l2.o`, `qeth_l3.o`, or `ism.o` according to enabled config symbols. `ctcm_dbug.o` is specifically built into `ctcm.o`.
