# Research: sources/linux/scripts/recordmcount.c

## Purpose
`recordmcount.c` rewrites relocatable kernel object files after compilation so ftrace can find instrumented function-call sites quickly. It appends `__mcount_loc` plus the corresponding relocation section to the object, and can turn ignored-section `mcount` calls into architecture-specific NOPs.

## Important APIs/Data Structures
The file owns the high-level ELF rewrite state: `file_map`, `file_end`, `file_append`, `file_updated`, `sb`, `gpfx`, `altmcount`, and endian conversion callbacks `w8`, `w`, and `w2`. Its file I/O helpers are `mmap_file()`, `ulseek()`, `uwrite()`, `write_file()`, and cleanup routines. Architecture callbacks include `make_nop_x86()`, `make_nop_arm()`, `make_nop_arm64()`, fake-relocation filters such as `arm_is_fake_mcount()`, `arm64_is_fake_mcount()`, `LARCH32_is_fake_mcount()`, and MIPS64 relocation accessors.

## Control Flow
`main()` parses `-w`, skips `kernel/trace/ftrace.o`, and calls `do_file()` per object. `do_file()` maps the file, selects endianness conversion, validates ET_REL ELF shape, chooses relocation type and callbacks from `e_machine`, dispatches to the macro-generated `do32()` or `do64()` from `recordmcount.h`, then writes an updated temporary file back over the object only if changes occurred.

## Dependencies
It depends on POSIX file APIs, `mmap`, `<elf.h>`, architecture relocation constants, and the macro implementation in `recordmcount.h`. It assumes the object file can be read whole and then rewritten via a sidecar `*.rc` file.

## Integration Points
Kbuild invokes it on compiled objects when dynamic ftrace needs `__mcount_loc`. It integrates with ftrace runtime patching, module loading, and architecture-specific relocation semantics.

## Risks
The tool edits binary ELF objects and has tight assumptions about relocation encodings, section headers, section-number extensions, and mcount symbol spelling. Unsupported `e_machine` values, missing symbols, duplicate `__mcount_loc`, or wrong NOP patterns can fail builds or leave trace calls unrecorded. Multiple concurrent writers to one object are explicitly unsafe.

## Test/Build Signals
Failures print object-specific errors and produce a nonzero aggregate exit status. Useful validation is a kernel build with dynamic ftrace across supported architectures, plus checking generated objects for one `__mcount_loc` and correct relocation type.
