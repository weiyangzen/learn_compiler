# Research: sources/linux/arch/arm/boot/compressed/misc.c

## Purpose
Provides the C-side decompressor runtime: error reporting, debug output, global decompressor state setup, architecture hook invocation, and the call into the selected compression backend.

## Important APIs/Data Structures
Important globals are `__machine_arch_type`, `output_data`, `free_mem_ptr`, and `free_mem_end_ptr`. Key functions are `putstr`, `error`, `__div0`, `decompress_kernel`, and `__fortify_panic`. The actual decompression backend is invoked through `do_decompress`, and platform hooks come from `arch_decomp_setup` plus the selected `CONFIG_UNCOMPRESS_INCLUDE` implementation.

## Control Flow
`decompress_kernel` stores the destination and scratch-memory bounds, records the architecture ID, runs EP93xx and generic architecture setup hooks, prints the boot banner, and calls `do_decompress(input_data, input_data_end - input_data, output_data, error)`. On success it prints the completion string; on failure or any fatal helper path it funnels into `error`, which emits a message and halts forever.

## Dependencies
Depends on `misc.h`, `CONFIG_UNCOMPRESS_INCLUDE`, and optionally `misc-ep93xx.h`. It consumes the compressed payload boundaries exported by `piggy.S`, low-level output routines from the architecture-specific uncompress include, and the division helper path from `lib1funcs.S` if compiler-generated code needs it.

## Integration Points
This is the primary C entry that `head.S` calls once relocation, stack, and cache setup are complete. It coordinates generic decompression policy with board-specific preconditions and bridges the assembly bootstrap to the backend inflater library.

## Risks
The code assumes the boot assembly provided valid output and scratch ranges; bad bounds can corrupt memory long before the full kernel starts. Error handling is intentionally terminal, so backend or platform mistakes become hard hangs. The direct use of global mutable state also means the code is not re-entrant by design.

## Test/Build Signals
The clearest runtime signals are the serial/debug strings `Uncompressing Linux...` and `done, booting the kernel.`. Build signals come from correct inclusion of the decompressor backend and architecture I/O hooks; link failures show up quickly if `do_decompress`, `putc`, or `flush` are missing.
