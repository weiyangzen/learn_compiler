# Research: sources/linux/virt/kvm/guest_memfd.c

## Purpose

`guest_memfd.c` implements KVM guest-private memory backed by anonymous in-kernel files. A guest_memfd inode owns the physical storage, while each guest_memfd file represents one VM's view and tracks memslot bindings. The implementation supports allocation, invalidation, optional mmap for initially shared memory, PFN retrieval for private mappings, and architecture-specific preparation/population hooks.

## Important APIs/Data Structures

- Global mount:
  - `kvm_gmem_mnt` for the pseudo filesystem.
- Per-file and per-inode structures:
  - `struct gmem_file`: `kvm`, xarray `bindings`, and inode list entry.
  - `struct gmem_inode`: NUMA `shared_policy`, VFS inode, list of associated gmem files, and flags.
- File/VFS operations:
  - `kvm_gmem_fops`
  - `kvm_gmem_vm_ops`
  - `kvm_gmem_aops`
  - `kvm_gmem_iops`
  - `kvm_gmem_super_operations`
- Public KVM APIs:
  - `kvm_gmem_init()` / `kvm_gmem_exit()`
  - `kvm_gmem_create()`
  - `kvm_gmem_bind()` / `kvm_gmem_unbind()`
  - `kvm_gmem_get_pfn()`
  - optional `kvm_gmem_populate()`
- Weak or optional architecture hooks include `kvm_arch_supports_gmem_init_shared()`, `kvm_arch_gmem_prepare()`, `kvm_arch_gmem_invalidate()`, and populate callbacks.

## Control Flow

Initialization creates a slab cache for custom inodes and mounts the `guest_memfd` pseudo filesystem. Creating a guest_memfd validates size and flags, allocates a file descriptor, creates a secure anonymous inode, configures address-space operations and inaccessible mapping behavior, allocates `struct gmem_file`, pins the VM, and installs the file.

Binding validates that the fd is a KVM guest_memfd belonging to the same VM, checks offset/size bounds, takes the mapping invalidation lock, rejects overlapping file-index bindings, stores the file pointer and page offset in the memslot, and records the memslot across the binding xarray. Unbind removes the xarray range and clears `slot->gmem.file`, coordinating with file release and memslot SRCU lifetimes.

Invalidation begins by walking all files associated with the inode and all bound memslots intersecting the file range. It maps file indexes back to GFNs, calls `kvm_mmu_invalidate_begin()`, unmaps matching GFN ranges, flushes remote TLBs if needed, and later calls `kvm_mmu_invalidate_end()`. Hole punching wraps page truncation with this begin/end invalidation sequence.

PFN retrieval gets an active file reference from the slot, verifies that the file and binding still match, obtains a locked folio, handles hardware poison, zeroes first-use pages, invokes architecture preparation, unlocks the folio, and returns the page/PFN to the caller.

Optional mmap is allowed only with the mmap flag and shared mapping permissions. Faults require `GUEST_MEMFD_FLAG_INIT_SHARED`, instantiate a page if needed, zero it, and return the folio page. NUMA policy hooks attach shared policy to the inode.

## Dependencies

- VFS and pseudo filesystem infrastructure: anon inodes, `alloc_file_pseudo()`, inode/file operations, `kern_mount()`.
- Page cache and folio APIs: `filemap_lock_folio()`, `__filemap_get_folio_mpol()`, truncation, migration/error hooks.
- KVM MMU invalidation helpers and memslot structures from `kvm_main.c`/`kvm_mm.h`.
- XArray tracks file-index-to-memslot bindings.
- NUMA policy support is conditional on `CONFIG_NUMA`.
- Architecture-specific gmem hooks are conditional on matching `CONFIG_HAVE_KVM_ARCH_GMEM_*` symbols.

## Integration Points

- `kvm_main.c` exposes `KVM_CREATE_GUEST_MEMFD` and calls `kvm_gmem_bind()` when creating `KVM_MEM_GUEST_MEMFD` memslots.
- KVM fault paths call `kvm_gmem_get_pfn()` to map private guest memory.
- Generic memory attributes interact with gmem through private/shared filters in invalidation.
- Architecture code can prepare pages for encryption/private use and populate pages from user-provided source memory.
- File release invalidates all active bindings and drops the VM reference taken at file creation.

## Risks

- Binding and invalidation must remain balanced under `filemap_invalidate_lock`; otherwise MMU invalidation begin/end accounting can break.
- File release races with memslot unbind and PFN lookup; the code relies on `get_file_active()`, `slots_lock`, and SRCU ordering.
- `KVM_MEM_GUEST_MEMFD` memslots are intentionally immutable except deletion; attempts to move or modify them are rejected or warned.
- The implementation currently assumes order-0 folios in important paths, despite comments preparing for huge folios.
- The source snapshot contains duplicated `return -EINVAL;` in `kvm_gmem_allocate()` and an extra opening brace at `__kvm_gmem_create()`, which are compile-level hazards in this checked-out file.
- Poisoned pages are not truncated automatically; userspace or architecture error handling must decide how to respond.

## Test/Build Signals

- Build requires `CONFIG_KVM_GUEST_MEMFD`; `kvm_mm.h` supplies stubs otherwise.
- Compile signal: the extra brace and duplicated line in this snapshot should be reviewed because they can break C parsing.
- Functional tests should cover guest_memfd creation, invalid flags, binding overlap, file close before memslot delete, hole punching, fallocate allocation, PFN lookup, hardware poison response, mmap allowed/denied cases, NUMA policy, and optional populate.
- TLB flush and MMU invalidation behavior should be validated when punching holes or freeing folios backing active private memory.
