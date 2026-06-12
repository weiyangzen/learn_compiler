# Research: sources/linux/scripts/mod/sumversion.c

## Purpose
`sumversion.c` computes module source version hashes for `MODULE_INFO(srcversion, ...)`.

## Important APIs/Data Structures
The exported API is `get_src_version(const char *modname, char sum[], unsigned sumlen)`. It uses an internal MD4 implementation over normalized source/dependency content. `struct md4_ctx` tracks hash state.

## Control Flow
For a module, it reads `<modname>.mod`, iterates listed object files, skips static libraries, opens each corresponding `.<object>.cmd`, finds `source_` and `deps_` entries, parses reachable source files in the same directory tree, strips whitespace, comments, escaped newlines, and preserves string literals before hashing.

## Dependencies
It depends on `modpost.h` for file helpers, `xalloc`, command dependency files emitted by Kbuild, and standard C/POSIX headers.

## Integration Points
`modpost.c` calls this when generating module `.mod.c` output so loaded modules can expose reproducible source identity metadata.

## Risks
Missing or malformed `.cmd` files cause warnings and may omit srcversion. The normalization intentionally ignores whitespace/comments, so it is not a byte-for-byte source checksum.

## Test/Build Signals
Successful operation fills a short ASCII MD4 digest used in `MODULE_INFO(srcversion, "...")`.
