# Research: sources/linux/fs/netfs/fscache_internal.h

## Purpose
`fscache_internal.h` is a small compatibility/internal include for FS-Cache code. It imports the broader netfs internal declarations and overrides `pr_fmt` so FS-Cache diagnostics use an `FS-Cache:` prefix.

## Important APIs/Data Structures
- Includes `internal.h`, thereby exposing all netfs and FS-Cache private declarations to FS-Cache compilation units.
- Defines `pr_fmt(fmt) "FS-Cache: " fmt` after undefining any prior `pr_fmt`.
- Does not declare standalone functions or structures.

## Control Flow
There is no runtime control flow. The file participates only in preprocessing. Its only behavioral effect is compile-time formatting of `pr_*()` log messages in translation units that include it.

## Dependencies
Depends entirely on `sources/linux/fs/netfs/internal.h` for actual symbols. It also relies on the Linux kernel logging convention that `pr_fmt` is consumed by `pr_notice`, `pr_err`, and related macros.

## Integration Points
This header is intended for FS-Cache implementation files that want the shared internal netfs/FS-Cache interfaces but different log branding from the default `netfs:` prefix in `internal.h`.

## Risks
Because it includes the full `internal.h`, it inherits a large private API surface. Include ordering matters: `pr_fmt` affects only subsequent logging macro expansion in the including translation unit. The file is currently minimal, so accidental addition of logic here could obscure whether a declaration belongs to the common internal header or the FS-Cache-specific layer.

## Test/Build Signals
No independent build artifact exists. Build validation is indirect: FS-Cache files compile with the desired private declarations and log messages from files using this header should be prefixed `FS-Cache:` rather than `netfs:`.
