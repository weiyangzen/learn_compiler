# Research: sources/linux/arch/um/kernel/dtb.c

## Purpose
- Implements UML device-tree loading from a host file, early FDT scanning, and the `dtb=` boot-parameter hook.

## Important APIs/Data Structures
- Primary callable surface includes `uml_dtb_init`, `uml_dtb_setup`.
- Lifecycle or registration hooks appear via `__uml_setup("dtb=", uml_dtb_setup,
"dtb=<file>\n"
"    Boot the kernel with the devicetree blob from the specified file.\n\n"
)`.

## Control Flow
- Framework entry usually starts through `__uml_setup("dtb=", uml_dtb_setup,
"dtb=<file>\n"
"    Boot the kernel with the devicetree blob from the specified file.\n\n"
)`, which makes the file part of UML boot or module-registration flow.
- Early control paths tend to enter through helpers such as `uml_dtb_init`, `uml_dtb_setup`, which prepare state or parse inputs before heavier work begins.

## Dependencies
- It directly includes `linux/init.h`, `linux/of_fdt.h`, `linux/printk.h`, `linux/memblock.h`, `init.h`, `um_arch.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Kernel-core dependencies show how this file plugs UML into generic Linux subsystems such as memory management, IRQ handling, boot parameter parsing, or procfs.

## Integration Points
- It participates in architecture lifecycle registration through `__uml_setup("dtb=", uml_dtb_setup,
"dtb=<file>\n"
"    Boot the kernel with the devicetree blob from the specified file.\n\n"
)`.

## Risks
- Memory-layout assumptions are sensitive here, so off-by-one ranges, stale sync markers, or wrong protection bits can turn into hard-to-debug guest faults.
- ABI and input-parsing behavior are worth watching because malformed command-line text or user buffers can steer early boot or low-level access paths.

## Test/Build Signals
- Registration/build signals include `__uml_setup("dtb=", uml_dtb_setup,
"dtb=<file>\n"
"    Boot the kernel with the devicetree blob from the specified file.\n\n"
)`, which shows how the file enters UML boot or module setup.
- The file contains no dedicated self-test logic, so validation comes from successful UML builds and the subsystem behavior that exercises these entry points at boot or runtime.
