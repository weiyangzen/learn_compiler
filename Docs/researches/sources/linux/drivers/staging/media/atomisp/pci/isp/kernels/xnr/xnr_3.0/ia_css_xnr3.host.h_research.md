# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/xnr/xnr_3.0/ia_css_xnr3.host.h

## Purpose
Declares the host interface for XNR3 scalar and VMEM parameter encoding.

## Important APIs/Data Structures
Exports `default_xnr3_config`, `ia_css_xnr3_encode()`, `ia_css_xnr3_vmem_encode()`, and `ia_css_xnr3_debug_dtrace()`.

## Control Flow
No executable flow. The declared APIs split DMEM-style scalar parameters from ISP2401 VMEM lookup data.

## Dependencies
Includes `ia_css_xnr3_param.h` and `ia_css_xnr3_types.h`.

## Integration Points
Used by XNR3 parameter setup in ISP2401-capable binaries.

## Risks
Callers must pass buffers matching the XNR3 parameter generation; XNR1 and XNR3 layouts are not compatible.

## Test/Build Signals
Compile checks declarations and type layout. XNR3-enabled pipeline tests should ensure both encoders are invoked.
