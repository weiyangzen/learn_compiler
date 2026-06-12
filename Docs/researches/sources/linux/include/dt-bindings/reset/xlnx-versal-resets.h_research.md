# Research: sources/linux/include/dt-bindings/reset/xlnx-versal-resets.h

## Purpose
Defines device-tree reset identifiers for Xilinx Versal reset IDs. These numeric constants are consumed by DTS reset specifiers and reset-controller drivers as a stable binding contract.

## Important APIs/data structures
The public API is 95 preprocessor constants. Main namespaces are `VERSAL_RST`; representative constants are `VERSAL_RST_PMC_POR`, `VERSAL_RST_PMC`, `VERSAL_RST_PS_POR`, `VERSAL_RST_PL_POR`, `VERSAL_RST_NOC_POR`, `VERSAL_RST_FPD_POR`, `VERSAL_RST_ACPU_0_POR`, `VERSAL_RST_ACPU_1_POR`, `VERSAL_RST_OCM2_POR`, `VERSAL_RST_PS_SRST`, `VERSAL_RST_PL_SRST`, `VERSAL_RST_NOC`, `VERSAL_RST_NPI`, `VERSAL_RST_SYS_RST_1`. There are no C structs or callable functions.

## Control flow
There is no executable control flow. The constants are selected in DTS or included driver code, compiled into numeric cells, and interpreted by the matching subsystem driver at probe or configuration time.

## Dependencies
Self-contained preprocessor header with only include guards and macro definitions; no runtime library or kernel object dependency is introduced by including it.

## Integration points
Integrated through `resets` and reset-controller provider cells in device trees; reset-controller drivers must keep their internal reset arrays aligned with these exported IDs.

## Risks
The numeric assignments are part of the device-tree ABI. Renumbering, reusing, or deleting constants can break existing DTS blobs; adding values must preserve existing IDs and driver table alignment.

## Test/build signals
Build signals are successful preprocessing by DTS and C consumers, with undefined-macro errors catching missing includes or misspelled constants. Runtime signals are provider-driver probe success and correct hardware behavior when the referenced IDs are exercised.
