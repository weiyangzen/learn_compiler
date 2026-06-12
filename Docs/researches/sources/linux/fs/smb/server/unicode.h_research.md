# Research: sources/linux/fs/smb/server/unicode.h

## Purpose
Declares KSMBD Unicode and NLS conversion APIs used by SMB path and share-name handling.

## Important APIs/Data Structures
The header exposes `smb_strtoUTF16`, `smb_strndup_from_utf16`, `smbConvertToUTF16`, and `ksmbd_extract_sharename`. It includes byte-order, Linux NLS, Linux Unicode, and UCS-2 utility headers.

## Control Flow
No executable control flow exists here. Consumers call these APIs when reading client UTF-16LE strings, constructing UTF-16LE responses, or extracting share names from tree-connect paths.

## Dependencies
Depends on kernel-only compilation through `__KERNEL__`, `struct nls_table`, `struct unicode_map`, and the kernel's UTF conversion helpers.

## Integration Points
Included by common protocol helpers, SMB2 command handlers, and VFS/name conversion paths. It is also used by 8.3 short-name generation to emit UTF-16LE short names.

## Risks
Function signatures mix byte counts and character counts depending on direction, so callers must be precise. The API assumes valid NLS table pointers supplied by connection/session setup.

## Test/Build Signals
Compile coverage comes from all name conversion users. Runtime signals include successful tree connect with Unicode share names, directory listing names encoded correctly for clients, and correct behavior with alternate local codepages.
