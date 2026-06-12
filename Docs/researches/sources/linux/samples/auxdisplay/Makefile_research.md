# Research: sources/linux/samples/auxdisplay/Makefile

## Purpose
Declares the CFAG12864B auxdisplay userspace example as an always-built sample program when the auxdisplay sample directory is selected.

## Important APIs/Data Structures
Uses `userprogs-always-y += cfag12864b-example`, the kbuild user program variable for sample tools.

## Control Flow
No local control flow beyond kbuild appending the program name to the user program list.

## Dependencies
Depends on `cfag12864b-example.c` and the parent `samples/Makefile` selecting `samples/auxdisplay` through `CONFIG_SAMPLE_AUXDISPLAY`.

## Integration Points
Connects Kconfig selection to compilation of the framebuffer/LCD demonstration tool.

## Risks
The file is minimal; risk is mainly stale target naming or parent build not selecting the directory.

## Test/Build Signals
With `CONFIG_SAMPLE_AUXDISPLAY=y`, a sample build should compile the `cfag12864b-example` user program.
