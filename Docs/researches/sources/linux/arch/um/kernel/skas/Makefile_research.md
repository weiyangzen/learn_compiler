# Research: sources/linux/arch/um/kernel/skas/Makefile

## Purpose
- Builds the SKAS kernel-side support objects and the embedded `stub_exe` helper binary used by UML userspace threads.

## Important APIs/Data Structures
- Build-facing assignments: `obj-y := stub.o mmu.o process.o syscall.o uaccess.o \`, `quiet_cmd_stub_exe = STUB_EXE $@`, `cmd_stub_exe = $(CC) -nostdlib -o $@ \`, `STUB_EXE_LDFLAGS = -Wl,-n -static`, `targets += stub_exe.dbg stub_exe $(stub_exe_objs-y)`, ....

## Control Flow
- Kbuild parses the assignments top-to-bottom and merges them into the surrounding build graph; there is no runtime control flow.

## Dependencies
- This file sits on the kernel-facing side of UML and depends on Linux core subsystems plus the host adapter APIs exposed through `os.h`/SKAS helpers.
- Its dependencies are other Kbuild variables and the included shared UML make rules rather than runtime libraries.

## Integration Points
- Integrates with the SKAS userspace-helper path, where kernel-side UML code mirrors state into traced host processes.

## Risks
- A small-looking build-script or linker-script edit can silently affect many unrelated objects because the scope is architectural rather than local.

## Test/Build Signals
- Primary validation is successful compilation and linkage of UML-related targets that consume this file.
