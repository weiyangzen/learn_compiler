# Research: sources/linux/arch/arm64/boot/dts/qcom/glymur-ipcc.h

## Purpose
This header publishes the inter-processor communication controller IDs for the Qualcomm Glymur platform. DTS files use these constants to describe mailbox channels without embedding undocumented numeric literals.

## Important APIs/data structures
The macros are organized by namespace: physical clients (`IPCC_MPROC_*`), compute-domain channels for level 0 and level 1 (`IPCC_COMPUTE_L0_*`, `IPCC_COMPUTE_L1_*`), and peripheral channels (`IPCC_PERIPH_*`). The data structure is effectively a stable ID table shared between DTS and the mailbox driver/binding.

## Control flow
No runtime flow exists in the header. The values are referenced from mailbox properties in DTS and resolved at compile time.

## Dependencies
It depends on the Glymur IPCC binding and mailbox driver using the same ID layout. Several numeric gaps imply hardware-defined numbering rather than a dense software enum.

## Integration points
Integration happens in SoC and board `.dtsi` files that connect APSS, LPASS, GPU, CDSP, PCIe, WPSS, or other remote processors to mailbox clients.

## Risks
The biggest risk is semantic drift between hardware manuals, bindings, and this header. Because the values are sparse and similar across namespaces, using the right namespace for the right mailbox domain matters as much as using the right number.

## Test/build signals
Build-time signals are minimal beyond successful macro resolution. Runtime signals include mailbox probe failures or nonfunctional remoteproc/rpmsg links if a channel ID is wrong.
