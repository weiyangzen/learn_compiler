# Research: sources/linux/security/bpf/hooks.c

## Purpose
`hooks.c` registers the BPF LSM as a kernel LSM when `CONFIG_BPF_LSM` is enabled. It creates the LSM blob-size metadata needed for BPF-local storage and declares the LSM identity used by the security framework.

## Important APIs/Data Structures
- `bpf_lsm_blob_sizes` is a `struct lsm_blob_sizes` instance with `.lbs_inode` set to `sizeof(struct bpf_storage_blob)`.
- `DEFINE_LSM(bpf)` registers the BPF LSM with `.name = "bpf"` and `.blobs = &bpf_lsm_blob_sizes`.
- The file includes `linux/lsm_hooks.h` and `linux/bpf_lsm.h`.

## Control Flow
There is no runtime control flow beyond static LSM registration. At initialization, the LSM framework consumes the `DEFINE_LSM(bpf)` descriptor and reserves inode blob storage for BPF LSM state.

## Dependencies
- Generic LSM registration infrastructure.
- BPF LSM storage definitions, especially `struct bpf_storage_blob`.
- Build inclusion from `security/bpf/Makefile` under `CONFIG_BPF_LSM`.

## Integration Points
- The security framework uses this descriptor to enable BPF LSM hook attachment and blob allocation.
- BPF programs relying on LSM storage depend on the inode blob size declared here.

## Risks
- Blob size mismatches would corrupt or under-allocate LSM storage.
- The file does not define hook functions itself; behavior depends on the BPF LSM infrastructure attaching programs elsewhere.
- The LSM name is user-visible in LSM ordering/configuration, so renaming it would be an ABI/configuration change.

## Test/Build Signals
- Build with `CONFIG_BPF_LSM=y` should compile this file and register an LSM named `bpf`.
- Runtime LSM ordering or enabled-LSM listings should include `bpf` when configured.
- Tests should confirm BPF LSM programs can attach and that inode local storage allocation works.
