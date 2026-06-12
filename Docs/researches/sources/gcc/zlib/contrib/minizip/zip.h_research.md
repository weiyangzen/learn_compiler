# Research: sources/gcc/zlib/contrib/minizip/zip.h

## Purpose
Declares the public MiniZip writer API for creating ZIP archives, opening members for writing, writing compressed or raw entry data, closing entries, and closing the archive. It also defines the basic error codes and metadata structures used by `zip.c`.

## Important APIs/data structures
- `zipFile`: opaque archive handle, either strongly typed under `STRICTZIP` or `voidp` otherwise.
- `tm_zip`: ZIP-specific timestamp structure with DOS-era year range semantics.
- `zip_fileinfo`: per-entry metadata carrying timestamps and file attributes.
- Error/status constants: `ZIP_OK`, `ZIP_ERRNO`, `ZIP_PARAMERROR`, `ZIP_BADZIPFILE`, `ZIP_INTERNALERROR`.
- Archive open APIs: `zipOpen()`, `zipOpen64()`, `zipOpen2()`, `zipOpen2_64()`, `zipOpen3()`.
- Entry-write APIs: `zipOpenNewFileInZip*()` family, including raw, password, strategy, and ZIP64 variants.
- Data/finalization APIs: `zipWriteInFileInZip()`, `zipCloseFileInZip()`, `zipCloseFileInZipRaw()`, `zipCloseFileInZipRaw64()`, `zipClose()`.
- Utility API: `zipRemoveExtraInfoBlock()`.

## Control flow
- The header itself has no runtime logic, but it defines the staged lifecycle the implementation follows: open archive, open entry, write bytes, close entry, repeat, then close archive.
- The overload ladder shows how higher-level helpers collapse onto the most configurable variant: simpler `zipOpenNewFileInZip()` forms delegate conceptually to the `_4` and `_4_64` forms implemented in `zip.c`.
- Optional append and custom I/O callback flows are visible through `zipOpen2*()` and `zipOpen3()`.

## Dependencies
- Includes `zlib.h` for zlib scalar types and export macros.
- Includes `ioapi.h` for custom file callback structures.
- Optionally includes `bzlib.h` when `HAVE_BZIP2` is enabled.
- Depends on C linkage guards for C++ interoperability.

## Integration points
- Implemented by `sources/gcc/zlib/contrib/minizip/zip.c`.
- Exported in Windows DLL builds via the Visual Studio `.def` files in `contrib/vstudio`.
- Intended to be consumed by MiniZip clients that need archive creation without directly dealing with ZIP record layouts.

## Risks
- The API surface is large and historically accreted; consumers can easily choose inconsistent variants, especially around `raw`, password, `windowBits`, and explicit ZIP64 flags.
- Comments note that callers must force `zip64=1` when uncompressed size exceeds `0xffffffff`; misuse can become a fatal close-time error.
- Traditional encryption is exposed as a password plus CRC interface, which inherits the weaknesses of legacy ZIP crypto.

## Test/build signals
- This header is designed as a stable public interface: it uses `ZEXPORT`, C++ guards, and backward-compatible function families.
- The Visual Studio DEF files in the assigned subset confirm that many declared functions are part of the DLL ABI.
- No standalone tests exist in the assigned subset for this header specifically; build success depends on ABI consistency with `zip.c` and `ioapi.h`.
