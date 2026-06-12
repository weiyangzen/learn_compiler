# Research: sources/linux/fs/smb/client/readdir.c

## Purpose
This file implements CIFS directory enumeration. It starts and advances SMB directory searches, decodes protocol-specific directory entry formats, converts them to `cifs_fattr`, emits Linux dirents, preloads the dcache, and cooperates with cached directory leases.

## Important APIs and Data Structures
- `cifs_readdir()` is the exported VFS readdir/iterate path.
- `struct cifs_dirent` is a normalized name/resume-key/inode container for many SMB find info levels.
- `cifs_prime_dcache()` preloads dentries and inodes from directory search results when safe.
- `cifs_fill_common_info()`, `cifs_posix_to_fattr()`, `cifs_dir_info_to_fattr()`, `cifs_fulldir_info_to_fattr()`, and `cifs_std_info_to_fattr()` convert find records to fattrs.
- `initiate_cifs_search()` and `_initiate_cifs_search()` issue `query_dir_first` and choose the correct info level.
- `find_cifs_entry()` locates the entry for the current `ctx->pos`, rewinding or issuing `query_dir_next` as needed.
- Cached-directory helpers `emit_cached_dirents()`, `add_cached_dirent()`, and accounting helpers maintain cached dirent lists under a cached FID.

## Control Flow
`cifs_readdir()` builds the full path, tries to open a cached directory, and either emits cached entries or starts a network search. It emits `.` and `..` through `dir_emit_dots()`, uses `find_cifs_entry()` to position the search buffer at the current VFS offset, then loops through entries in the SMB response. Each entry is normalized by `cifs_fill_dirent()`, dot entries are skipped, Unicode names are converted to the local charset when needed, fattrs are produced from the selected info level, inode numbers are trusted only when server inode numbers are enabled, and `cifs_dir_emit()` emits the entry while optionally adding it to a cache.

Search initialization selects info level according to Unix extensions, SMB3 POSIX extensions, NT find capability, and `serverino` mount policy. It includes backup search flags when backup credentials apply. If a server does not support server inode numbers, it disables that mount option and retries.

Positioning uses the search info buffer's `index_of_last_entry` and `entries_in_buffer`. If the caller seeks backward or the directory changed, the code closes the current search, frees the cached SMB buffer, restarts search, and saves a resume key from the last entry. Otherwise it issues `query_dir_next` until the requested index is in the current buffer. `nxt_dir_entry()` validates offsets and bounds against the calculated SMB size.

## Dependencies
The file depends on Linux dir_context, dentry, inode, NLS conversion, page/path allocation, and VFS dcache APIs. CIFS dependencies include server directory ops, cached directory infrastructure, inode/fattr conversion helpers from `inode.c`, time conversion from `netmisc.c`, reparse parsing, backup credential checks, and path building helpers.

## Integration Points
`inode.c` installs CIFS directory file operations that call `cifs_readdir()`. Directory results feed `cifs_prime_dcache()` and `cifs_iget()` to populate inode cache. Cached directory leases integrate with `cached_dir.c` through `open_cached_dir()` and `close_cached_dir()`. Reparse and Minshall+French symlink handling is deferred by marking entries for later revalidation when directory query data is insufficient.

## Risks
- Directory response parsing is exposed to untrusted server data; length, offset, Unicode byte length, and end-of-buffer checks are critical.
- VFS `ctx->pos` is synthetic and skips dot entries; cached dirent replay must preserve original positions to keep seek behavior stable.
- Dcache priming must avoid creating dentries for reparse/special files that immediately need revalidation, or it can waste work and cache misleading attributes.
- Server inode number fallback changes hardlink and inode identity behavior mid-mount.
- Cached directory accounting must remain synchronized across per-tcon and global byte/entry counters.

## Test and Build Signals
- Runtime tests should cover empty directories, large directories spanning multiple SMB buffers, seekdir/telldir rewinds, Unicode names, malformed `NextEntryOffset`, POSIX info, Unix info, standard info, serverino fallback, reparse entries, Minshall+French candidates, cached directory replay, and backup credential enumeration.
- Build should cover SMB3 POSIX extensions, legacy Unix extensions, debug paths, and cached-directory support.
