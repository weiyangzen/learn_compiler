# Research: sources/linux/include/dt-bindings/sound/qcom,q6asm.h

## Purpose
Defines device-tree audio binding constants for Qualcomm Q6 ASM stream IDs. The constants encode codec options, DAI IDs, routing selectors, clock roles, or hardware modes used by sound-card and codec nodes.

## Important APIs/data structures
The public API is 19 preprocessor constants. Main namespaces are `MSM_FRONTEND`, `Q6ASM_DAI`; representative constants are `MSM_FRONTEND_DAI_MULTIMEDIA1`, `MSM_FRONTEND_DAI_MULTIMEDIA2`, `MSM_FRONTEND_DAI_MULTIMEDIA3`, `MSM_FRONTEND_DAI_MULTIMEDIA4`, `MSM_FRONTEND_DAI_MULTIMEDIA5`, `MSM_FRONTEND_DAI_MULTIMEDIA6`, `MSM_FRONTEND_DAI_MULTIMEDIA7`, `MSM_FRONTEND_DAI_MULTIMEDIA8`, `MSM_FRONTEND_DAI_MULTIMEDIA9`, `MSM_FRONTEND_DAI_MULTIMEDIA10`, `MSM_FRONTEND_DAI_MULTIMEDIA11`, `MSM_FRONTEND_DAI_MULTIMEDIA12`, `MSM_FRONTEND_DAI_MULTIMEDIA13`, `MSM_FRONTEND_DAI_MULTIMEDIA14`. There are no C structs or callable functions.

## Control flow
There is no executable control flow. The constants are selected in DTS or included driver code, compiled into numeric cells, and interpreted by the matching subsystem driver at probe or configuration time.

## Dependencies
Self-contained preprocessor header with only include guards and macro definitions; no runtime library or kernel object dependency is introduced by including it.

## Integration points
Integrated through codec, DAI, and sound-card device-tree properties. ALSA SoC drivers use the constants to map declarative hardware descriptions to register fields or DAI indexes.

## Risks
The numeric assignments are part of the device-tree ABI. Renumbering, reusing, or deleting constants can break existing DTS blobs; adding values must preserve existing IDs and driver table alignment.

## Test/build signals
Build signals are successful preprocessing by DTS and C consumers, with undefined-macro errors catching missing includes or misspelled constants. Runtime signals are provider-driver probe success and correct hardware behavior when the referenced IDs are exercised.
