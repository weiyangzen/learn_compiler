# Research: sources/linux/fs/ext4/symlink.c

## Purpose

`symlink.c` provides ext4 symlink inode operations. Most non-fast symlink behavior is delegated to generic VFS/pagecache code elsewhere, while this file supplies ext4-specific link retrieval for encrypted, inline-data, block-backed, and fast symlinks plus symlink-specific getattr adjustment for encrypted links.

## Important APIs/Data Structures

- `ext4_encrypted_get_link()` implements `.get_link` for encrypted symlinks. It reads the ciphertext source from either `EXT4_I(inode)->i_data` for fast symlinks or block 0 via `ext4_bread()`, then calls `fscrypt_get_symlink()`.
- `ext4_encrypted_symlink_getattr()` combines `ext4_getattr()` with `fscrypt_symlink_getattr()` so encrypted symlink size reporting matches fscrypt expectations.
- `ext4_get_link()` implements `.get_link` for ordinary non-fast symlinks, including legacy inline-data symlinks and block-backed symlinks.
- `ext4_free_link()` is the delayed-call cleanup function for buffer-head-backed symlink targets.
- `ext4_encrypted_symlink_inode_operations`, `ext4_symlink_inode_operations`, and `ext4_fast_symlink_inode_operations` expose VFS inode operation tables.
- Important data objects are `struct inode`, `struct dentry`, `struct delayed_call`, `struct buffer_head`, and the ext4 inode-private `i_data` array used by fast symlinks.

## Control Flow

Encrypted symlink lookup enters `ext4_encrypted_get_link()`. If called in an RCU-walk context without a dentry, it returns `-ECHILD`. Fast encrypted symlinks use the inode's inline `i_data` bytes as the encrypted link body. Slower encrypted symlinks read logical block 0 with `ext4_bread()`, reject a missing block as filesystem corruption, and pass the bytes plus maximum size to `fscrypt_get_symlink()`. Any buffer head is released after fscrypt has set up the delayed cleanup.

Plain symlink lookup enters `ext4_get_link()`. If the inode has inline data, ext4 refuses RCU lookup without a dentry, calls `ext4_read_inline_link()`, and arranges `kfree_link` cleanup for the allocated link. Otherwise, RCU lookup uses `ext4_getblk(... EXT4_GET_BLOCKS_CACHED_NOWAIT)` and only succeeds when the cached buffer is already uptodate; non-RCU lookup uses `ext4_bread()`. The block-backed result is NUL-terminated with `nd_terminate_link()`, and the buffer head is retained until VFS delayed-call cleanup invokes `ext4_free_link()`.

Fast unencrypted symlinks bypass this file's custom reader at operation time by using `simple_get_link`.

## Dependencies

The file includes Linux VFS/namei APIs and ext4 headers. It depends on ext4 inode helpers such as `EXT4_I()`, `ext4_inode_is_fast_symlink()`, `ext4_has_inline_data()`, `ext4_read_inline_link()`, `ext4_bread()`, `ext4_getblk()`, and `ext4_buffer_uptodate()`. It also depends on fscrypt symlink APIs and xattr/list/getattr/setattr operations declared through ext4 headers.

## Integration Points

- VFS inode operations use these operation tables when ext4 instantiates symlink inodes.
- fscrypt integrates through `fscrypt_get_symlink()` and `fscrypt_symlink_getattr()`.
- Generic VFS path walk integrates via `.get_link`, `struct delayed_call`, `simple_get_link`, and `nd_terminate_link()`.
- Ext4 xattr and metadata attribute paths integrate through `.setattr = ext4_setattr`, `.getattr = ext4_getattr` or encrypted getattr, and `.listxattr = ext4_listxattr`.

## Risks

- RCU lookup behavior is intentionally conservative. Returning anything other than `-ECHILD` when the block is unavailable or not uptodate could violate path-walk constraints.
- Missing symlink block handling reports `-EFSCORRUPTED`; callers rely on this to distinguish corruption from normal cache miss.
- Buffer-head lifetime depends on delayed-call setup. Releasing the buffer before the VFS is done with `bh->b_data` would create a use-after-free; failing to release it would leak references.
- `nd_terminate_link()` uses `inode->i_size` and `s_blocksize - 1`; bad inode sizes or missing validation elsewhere can affect string termination behavior.
- Inline-data symlink support is read-only for leftovers, according to the local comment. Adding creation support would require broader inline-data invariants not present here.

## Test/Build Signals

- Build signals depend on ext4 and fscrypt-enabled configurations because encrypted symlink operations call fscrypt helpers.
- Path-walk tests should cover fast symlinks, block-backed symlinks, encrypted symlinks, inline-data legacy symlinks, RCU lookup fallback, and corrupt symlink blocks.
- Attribute tests should verify encrypted symlink `lstat` size adjustment through `fscrypt_symlink_getattr()`.
- Fault tests should exercise `ext4_bread()` errors, missing block 0, and cached-nowait misses in RCU mode.
