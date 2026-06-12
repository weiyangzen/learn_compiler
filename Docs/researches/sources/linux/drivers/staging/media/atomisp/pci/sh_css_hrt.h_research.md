# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_hrt.h

## Purpose
`sh_css_hrt.h` declares the CSS HRT/SP control surface used by host code to start SP activities, wait for SP completion, and test whole-system idleness.

## Important APIs/Data Structures
Declared APIs are `sh_css_hrt_sp_start_si()`, `sh_css_hrt_sp_start_copy_frame()`, `sh_css_hrt_sp_start_isp()`, `sh_css_hrt_sp_wait()`, and `sh_css_hrt_system_is_idle()`. This header does not define custom data structures.

## Control Flow
There is no implementation flow in this header. The declarations imply a start/wait sequence for SP work and a diagnostic idleness query around hardware synchronization points.

## Dependencies
The file includes `<sp.h>`, `<isp.h>`, and `<ia_css_err.h>`, so consumers inherit low-level SP/ISP identifiers and CSS error typing.

## Integration Points
The header is included by HRT implementation code and parameter/shading code that needs hardware state awareness. It bridges higher-level CSS host code with SP/ISP HRT register control.

## Risks
The start functions are declared here but not implemented in the paired file shown in this work item, so their definitions must come from another compilation unit. Header users are tightly coupled to low-level SP/ISP headers.

## Test/Build Signals
The main signal is link success for all declared functions. Runtime signals come from SP start/wait paths and idleness checks during stream start/stop and CSS teardown.
