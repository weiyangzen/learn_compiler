# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_2/ia_css_anr2.host.h

## Purpose
This host header declares ANR2 VMEM encoding and debug trace support.

## Important APIs/Data Structures
It declares `ia_css_anr2_vmem_encode()` and `ia_css_anr2_debug_dtrace()`, and includes public threshold types, VMEM parameter layout, and the default threshold table declaration.

## Control Flow
No local flow exists. Generated parameter code calls the encoder when ANR2 VMEM is present.

## Dependencies
It includes `sh_css_params.h`, `ia_css_anr2_types.h`, `ia_css_anr2_param.h`, and `ia_css_anr2_table.host.h`.

## Integration Points
It connects generated ISP parameter processing with ANR2's table defaults and VMEM parameter format.

## Risks
The header pulls in `sh_css_params.h`, so changes to broader parameter definitions can affect this small kernel interface. The encode function does not promise validation.

## Test/Build Signals
Build validates ANR2 declarations and default table linkage. Runtime validation is ANR2 parameter application in binaries that expose the VMEM block.
