# Research: sources/linux/fs/smb/client/unc.c

## Purpose
This file provides two small UNC path parsing helpers for the SMB client. It extracts the server hostname and share name portions from a UNC string that uses backslash separators, returning freshly allocated strings or encoded error pointers.

## Important APIs/Data Structures
- `extract_hostname(const char *unc)`: skips leading backslashes, finds the next backslash delimiter, and returns a `kmalloc`-allocated hostname.
- `extract_sharename(const char *unc)`: assumes the UNC starts with two leading separator characters, finds the share delimiter after the hostname, and returns a `kstrdup` copy of the share tail.
- Error handling uses `ERR_PTR(-EINVAL)` for malformed UNC input and `ERR_PTR(-ENOMEM)` for allocation failure.

## Control Flow
`extract_hostname()` rejects strings shorter than three bytes, consumes any leading `\` characters, requires a non-empty host, then copies bytes up to the next `\`. `extract_sharename()` skips the first two bytes, searches for the next `\`, advances past it, and duplicates everything remaining as the share name.

## Dependencies
The implementation depends on kernel allocation and string helpers from `<linux/slab.h>`, `<linux/fs.h>`, `<linux/inet.h>`, and `<linux/ctype.h>`, plus SMB client declarations from `cifsglob.h` and `cifsproto.h`.

## Integration Points
These helpers integrate with mount/session setup code that parses UNC mount targets before connecting to a server tree. Callers own the returned memory and must use `IS_ERR()`/`PTR_ERR()` before consuming the result.

## Risks
- `extract_sharename()` assumes at least two leading characters and does not independently validate `strlen(unc)`, so callers must pass normalized UNC strings.
- The parser is byte-oriented and separator-specific; changes to accepted UNC forms or DFS/path normalization must preserve the delimiter assumptions.
- Host extraction skips any number of leading backslashes, while share extraction skips exactly two bytes, so the two helpers have subtly different tolerance.

## Test/Build Signals
There are no local tests in this file. Useful signals are successful CIFS/SMB client compilation, mount tests with valid `\\server\share` paths, and negative tests for short, separator-only, or missing-share UNC strings.
