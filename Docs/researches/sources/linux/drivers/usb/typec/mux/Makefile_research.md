# Research: sources/linux/drivers/usb/typec/mux/Makefile

## Purpose
`mux/Makefile` maps Type-C mux Kconfig symbols to the concrete driver object files built in this directory.

## Important APIs/Data Structures
- Object rules use standard `obj-$(CONFIG_...) += file.o` syntax.
- Mappings include FSA4480, GPIO SBU, PI3USB30532, Intel PMC, IT5205, NB7VPQ904M, PS883X, PTN36502, TUSB1046, and WCD939X USBSS.

## Control Flow
- Makefile logic is declarative. Kbuild includes object files when the corresponding Kconfig symbol is `y` or `m`.

## Dependencies
- Depends on Kconfig symbols from `mux/Kconfig`.
- Object files depend on the Type-C mux core and each driver's transport/subsystem dependencies.

## Integration Points
- Used by the parent USB Type-C build to compile mux subdirectory drivers.
- Module names normally derive from the object filenames.

## Risks
- Kconfig/Makefile drift can leave a selectable driver unbuilt or an object unreachable.
- Renaming source files requires synchronized updates here and in Kconfig help text/module references.

## Test/Build Signals
- `make M=drivers/usb/typec/mux` or full kernel builds with each symbol as `m` should produce the expected modules.
- Static validation can compare `CONFIG_TYPEC_MUX_*` entries against object lines.
