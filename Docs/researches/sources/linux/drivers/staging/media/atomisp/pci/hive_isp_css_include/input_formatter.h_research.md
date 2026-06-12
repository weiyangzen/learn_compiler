# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_include/input_formatter.h

## Purpose
This header combines input formatter local, public, and private interfaces behind the storage-class include pattern. It is an include-boundary file rather than a runtime implementation, so its main job is to expose the module contract consistently to host-side CSS code.

## Important APIs/Data Structures
The important API surface is pulled in through `system_local.h`, `input_formatter_local.h`, `input_formatter_public.h`, `input_formatter_private.h`. The file declares no direct functions; it controls linkage/import behavior through `STORAGE_CLASS_INPUT_FORMATTER_H`, `STORAGE_CLASS_INPUT_FORMATTER_C`, `STORAGE_CLASS_INPUT_FORMATTER_H`, `STORAGE_CLASS_INPUT_FORMATTER_C`.

## Control Flow
There is no runtime control flow. At preprocessing time the include guard admits the file once, storage-class macros are set for header inclusion, public/local/private fragments are included, and the macros are reset for C-file inclusion compatibility.

## Dependencies
The wrapper depends on the included CSS `system_local` layer and the module-specific local, public, and private headers listed above. Those included contracts define the actual register, state, or memory operations.

## Integration Points
Other AtomISP CSS files include this wrapper when they need the complete `input_formatter.h` module interface without selecting each fragment manually. It also standardizes the storage-class macro names expected by generated or shared CSS sources.

## Risks
The risk is mostly build-time coupling: changing include order or storage-class macro names can alter declarations across generated CSS code. Because this wrapper hides the real declarations in other fragments, missing include paths can appear as broad compile failures.

## Test/Build Signals
Build signals are successful preprocessing and compilation of AtomISP CSS users that include `input_formatter.h`. A useful check is that the include guard prevents duplicate declarations and that the storage-class macros do not leak after the file is included.
