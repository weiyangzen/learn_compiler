# Research: sources/linux/lib/lz4/Makefile

## Purpose
This Makefile selects the LZ4 library objects that are built when kernel configuration enables LZ4 compression and decompression support.

## Important APIs/Data Structures
- `obj-$(CONFIG_LZ4_COMPRESS) += lz4_compress.o` builds the normal LZ4 compressor object.
- `obj-$(CONFIG_LZ4HC_COMPRESS) += lz4hc_compress.o` builds the high-compression variant.
- `obj-$(CONFIG_LZ4_DECOMPRESS) += lz4_decompress.o` builds the decompressor.
- The file has no C data structures; its API is Kbuild object selection.

## Control Flow
- Kbuild evaluates the `CONFIG_*` symbols and appends the matching object files to the directory build list.
- No runtime flow exists in this Makefile; it only controls which translation units are compiled and linked.
- Compression/decompression behavior is provided by the selected C files outside this work item.

## Dependencies
- Depends on Kbuild variable expansion and configuration symbols `CONFIG_LZ4_COMPRESS`, `CONFIG_LZ4HC_COMPRESS`, and `CONFIG_LZ4_DECOMPRESS`.
- The object filenames must correspond to C sources in the same directory.

## Integration Points
- Integrated with kernel subsystems that select LZ4 support through Kconfig and then link against the resulting lib objects.
- Serves as the build bridge between configuration choices and the LZ4 implementation files.

## Risks
- A wrong config symbol or object name silently omits needed compression support or causes build failures.
- Adding new LZ4 variants requires matching Kconfig symbols and source files.
- Because this file is tiny, behavior changes are entirely build-system visible.

## Test/Build Signals
- Build signal: enabling each LZ4 config builds the corresponding object without missing-file errors.
- Runtime signal: subsystems depending on selected LZ4 compressor/decompressor symbols link and execute their own compression tests.
