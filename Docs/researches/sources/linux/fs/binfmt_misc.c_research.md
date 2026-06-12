# Research: sources/linux/fs/binfmt_misc.c

## Purpose
This file implements `binfmt_misc`, a binary-format handler and pseudo-filesystem that lets users register executable handlers matched by filename extension or file magic. It supports per-user-namespace instances, filesystem files for registration/status, and an exec-time loader that rewrites argv and opens the configured interpreter.

## Important APIs/Data Structures
- `Node` represents one registered handler: list linkage, flags, magic/mask/offset, interpreter path, dentry, optional pinned interpreter file, and `refcount_t users`.
- `struct binfmt_misc` is accessed through `user_ns->binfmt_misc` and contains the handler list, list lock, and global enabled state.
- `misc_format` is the registered `linux_binfmt`; `bm_fs_type` is the registered `binfmt_misc` filesystem.
- File operations are split across `/register`, `/status`, and per-entry files.
- Flags include preserve argv0 (`P`), open binary (`O`), credentials (`C`), and open interpreter file at registration (`F`).

## Control Flow
At exec time, `load_misc_binary()` loads the nearest namespace handler set with `load_binfmt_misc()`, checks global enablement, finds and references a matching `Node`, rejects inaccessible script paths, adjusts argv according to flags, sets `have_execfd` and credential behavior when requested, changes the interpreter string, and opens/clones the interpreter.

Registration flows through `bm_register_write()`: parse user input with `create_entry()`, optionally open and pin the interpreter for `F`, then `add_entry()` creates a persistent dentry and inserts the node under the namespace list lock. Status writes use `parse_command()` to enable, disable, or delete entries/all entries. Removal detaches list entries and invokes `locked_recursive_removal()`, with final memory/file release deferred by `put_binfmt_handler()` until active exec users drop references.

Mount setup uses `bm_init_fs_context()`, `bm_get_tree()`, and `bm_fill_super()` to lazily allocate a namespace-local `struct binfmt_misc`, publish it with release semantics, and create `status` and `register` files.

## Dependencies
The file depends on VFS pseudo-filesystem helpers, user namespaces, exec/binfmt APIs, user-copy APIs, string unescape/hex helpers, dentry/inode operations, and file opening/credential APIs such as `open_exec()`, `file_clone_open()`, `deny_write_access()`, and `scoped_with_creds()`.

## Integration Points
`init_misc_binfmt()` registers both the filesystem and binfmt handler; `exit_misc_binfmt()` unregisters both. The loader integrates with `linux_binprm` fields including `interp`, `interp_flags`, `argc`, `have_execfd`, `execfd_creds`, and `interpreter`. The filesystem is mountable in user namespaces via `FS_USERNS_MOUNT`.

## Risks
- Registration parsing accepts escaped binary data; delimiter, mask-length, offset, and `BINPRM_BUF_SIZE` validation must remain exact.
- Handler lifetime is concurrent with exec; the list lock and `users` refcount are central to avoiding use-after-free.
- Namespace fallback to ancestor handlers depends on acquire/release ordering.
- `F` handlers pin interpreter files and require write-access restoration during cleanup.
- In the provided source, `load_misc_binary()` has a duplicated unconditional `goto ret;` after interpreter open error handling, before `bprm->interpreter` assignment. If compiled as shown, successful interpreter opens would still exit through cleanup and prevent execution, which is a serious behavioral risk.

## Test/Build Signals
Signals include successful `binfmt_misc` filesystem registration/mount, per-namespace mount behavior, registering extension and magic handlers, toggling entries and global status, deleting handlers during concurrent exec, exercising `P/O/C/F` flags, and verifying malformed register strings return `-EINVAL` or `-EFAULT`.
