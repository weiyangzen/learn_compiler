# Research: sources/linux/arch/arm64/boot/dts/qcom/Makefile

## Purpose
This is the Qualcomm arm64 DTS build manifest. It registers a very large matrix of phone, laptop, router, reference-board, and hypervisor-enabled DTBs for the QCOM platform family.

## Important APIs/data structures
The file uses three recurring kbuild structures: `dtb-$(CONFIG_ARCH_QCOM) += ...` for ordinary outputs, `<name>-dtbs := <base>.dtb <overlay>.dtbo` for build-time overlay application tests, and `*-el2-dtbs := <base>.dtb <el2>.dtbo` for hypervisor-enabled composite outputs. The presence of many `-el2` products shows this file is also the composition point for virtualization-oriented variants.

## Control flow
Kbuild evaluates `CONFIG_ARCH_QCOM`, adds all declared outputs, and for each `-dtbs :=` tuple generates a derived DTB by applying one or more overlays to a symbol-enabled base tree.

## Dependencies
It depends on the QCOM DTS/DTBO sources named here, on overlay support in the arm64 DTS build, and on configuration enabling `CONFIG_ARCH_QCOM`.

## Integration points
This file sits between the Qualcomm DTS subtree and the generic arm64 `dtbs` target. It also integrates overlay test artifacts for camera mezzanines, industrial or vision add-ons, and EL2 virtualization overlays.

## Risks
Because the file is large and frequently extended, stale filenames and mismatched overlay tuples are the main maintenance risk. EL2 tuples are especially sensitive because they bind specific base boards to a specific hypervisor overlay family.

## Test/build signals
Signals are successful `dtbs` builds, creation of the derived `.dtb` outputs named after overlay applications, and absence of missing-source or overlay-resolution errors from `dtc`.
