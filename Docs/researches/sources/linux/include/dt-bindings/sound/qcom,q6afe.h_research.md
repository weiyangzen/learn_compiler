# Research: sources/linux/include/dt-bindings/sound/qcom,q6afe.h

## Purpose
Defines device-tree audio binding constants for Qualcomm Q6 AFE DAI IDs. The constants encode codec options, DAI IDs, routing selectors, clock roles, or hardware modes used by sound-card and codec nodes.

## Important APIs/data structures
The public API is 0 preprocessor constants. Main namespaces are none; representative constants are none. There are no C structs or callable functions.

## Control flow
There is no executable control flow. The constants are selected in DTS or included driver code, compiled into numeric cells, and interpreted by the matching subsystem driver at probe or configuration time.

## Dependencies
Depends on included binding/kernel helper headers: `dt-bindings/sound/qcom,q6dsp-lpass-ports.h`. Otherwise the file is preprocessor-only and does not require runtime symbols.

## Integration points
Integrated through codec, DAI, and sound-card device-tree properties. ALSA SoC drivers use the constants to map declarative hardware descriptions to register fields or DAI indexes.

## Risks
The numeric assignments are part of the device-tree ABI. Renumbering, reusing, or deleting constants can break existing DTS blobs; adding values must preserve existing IDs and driver table alignment.

## Test/build signals
Build signals are successful preprocessing by DTS and C consumers, with undefined-macro errors catching missing includes or misspelled constants. Runtime signals are provider-driver probe success and correct hardware behavior when the referenced IDs are exercised.
