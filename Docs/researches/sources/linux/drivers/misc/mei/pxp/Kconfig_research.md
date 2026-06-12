# Research: sources/linux/drivers/misc/mei/pxp/Kconfig

## Purpose
This Kconfig fragment declares the `INTEL_MEI_PXP` option, enabling Intel PXP services over the MEI client bus. It controls whether `mei_pxp.c` is built and makes the MEI-to-graphics protected-content bridge available.

## Important APIs/data structures
The relevant symbol is `config INTEL_MEI_PXP`, a tristate option described as "Intel PXP services of ME Interface". It depends on `INTEL_MEI_ME` and on at least one graphics driver interface being available: `DRM_I915!=n`, `DRM_XE!=n`, or `COMPILE_TEST`.

## Control flow
Kconfig has no runtime flow. At configuration time, this option becomes visible only when its dependencies are satisfied. If selected as built-in or module, the paired Makefile builds `mei_pxp.o`.

## Dependencies
`INTEL_MEI_ME` is mandatory because PXP relies on MEI ME transport. The DRM dependency reflects that this MEI client is useful as a component provider for Intel graphics protected-content support. `COMPILE_TEST` allows broader build coverage without a full runtime graphics stack.

## Integration points
The symbol is consumed by `drivers/misc/mei/pxp/Makefile`. At runtime, the resulting driver registers on the MEI client bus and binds to Intel graphics through the Linux component framework.

## Risks
The dependency is broad enough to allow either i915 or Xe headers/interfaces. If graphics component interfaces change without synchronized MEI PXP updates, builds selected through this option may fail. Runtime availability still depends on a matching firmware MEI client UUID, not just Kconfig selection.

## Test/build signals
Build signals are menuconfig visibility and successful compilation with `CONFIG_INTEL_MEI_PXP=m` or `=y`, including `COMPILE_TEST`. Runtime signal is the `mei_pxp` MEI client driver probing and binding to an Intel graphics component.
