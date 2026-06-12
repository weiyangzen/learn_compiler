# Research: sources/linux/drivers/misc/mei/gsc_proxy/Kconfig

## Purpose
This Kconfig entry controls the Intel MEI GSC proxy client driver.

## Important APIs/Data Structures
The symbol is `INTEL_MEI_GSC_PROXY`, a tristate depending on `INTEL_MEI_ME` and `DRM_I915!=n || DRM_XE!=n || COMPILE_TEST`.

## Control Flow
There is no runtime flow. Enabling the symbol allows the GSC proxy MEI client driver to be built so it can bridge Intel graphics proxy users to ME firmware services.

## Dependencies
The dependencies reflect both sides of the bridge: MEI ME support for firmware messaging and i915/xe DRM integration for the component consumer, with compile-test override.

## Integration Points
The parent MEI Makefile enters the `gsc_proxy/` directory when this symbol is enabled. The driver built there registers on the MEI client bus and participates in the DRM component framework.

## Risks
If graphics support is absent at runtime, the MEI client driver may load but fail to bind a matching component master/slave pair. Kconfig prevents common build-time missing-header cases by tying to DRM provider symbols.

## Test/Build Signals
Build output is `mei_gsc_proxy.o` or its module. Runtime success requires a MEI client with the GSC proxy UUID and a matching built-in Intel VGA component.
