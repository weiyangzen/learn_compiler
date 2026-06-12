# Research: sources/linux/fs/jffs2/compr.h

## Purpose
Defines the shared compression interface used by JFFS2 core code and compression backend modules.

## Important APIs/data structures
- `struct jffs2_compressor` describes a backend: list link, priority, name, on-flash compression id, function pointers, use count, disabled flag, selection buffer, and statistics.
- Compression mode constants define none, priority, size, favour-LZO, force-LZO, and force-zlib policies.
- Priority constants order registered backends.
- Public APIs include compressor register/unregister, init/exit, `jffs2_compress()`, `jffs2_decompress()`, and `jffs2_free_comprbuf()`.

## Control flow
This header has no runtime control flow, but compile-time flow is significant. Backend init/exit prototypes become real declarations when their `CONFIG_JFFS2_*` symbols are enabled and inline no-op stubs otherwise. `jffs2_compressors_init()` can call every backend initializer unconditionally because this header normalizes disabled backends to success.

## Dependencies
- Includes Linux kernel, list, type, slab, errno, fs, and JFFS2 public headers.
- Includes `jffs2_fs_i.h`, `jffs2_fs_sb.h`, and `nodelist.h` for the core inode/superblock types used by function signatures.

## Integration points
- Included by every compressor backend and by the central compressor registry.
- Exposes compressor IDs from `<linux/jffs2.h>` to write/read code through the compression function signatures.
- Provides the config abstraction used by module initialization in the JFFS2 superblock setup path.

## Risks
- `char compr` stores JFFS2 compression ids; type width and signedness are easy to overlook when adding ids.
- The function pointer contract requires backends to update source and destination lengths precisely; wrong updates corrupt write accounting.
- Disabled or decompress-only backends must set `compress` or `disabled` correctly or selection logic may call an unsupported backend.

## Test/build signals
- Header correctness is exercised by building all compressor config combinations.
- Warnings about missing prototypes or incompatible function pointer signatures indicate backend contract drift.
- Runtime validation comes from successful mount, write, read, and GC paths with each enabled compression mode.
