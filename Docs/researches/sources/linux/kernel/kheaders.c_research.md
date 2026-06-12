# Research: sources/linux/kernel/kheaders.c

## Purpose
`kheaders.c` exposes the kernel build headers as a compressed tarball through sysfs. It is used by tracing and eBPF tooling that needs the headers matching the running kernel.

## Important APIs and Data Structures
- Inline assembly defines `kernel_headers_data` and `kernel_headers_data_end` in `.rodata` using `.incbin "kernel/kheaders_data.tar.xz"`.
- `kheaders_attr` is a read-only `struct bin_attribute` for `kheaders.tar.xz`.
- Module lifecycle uses `ikheaders_init()` and `ikheaders_cleanup()`.

## Control Flow
At module/init time, `ikheaders_init()` sets `kheaders_attr.private` to the embedded tarball start and computes the size from the linker symbols. It then creates the binary sysfs file under `kernel_kobj`. Cleanup removes the binary file.

## Dependencies
The file depends on `kernel_kobj` from ksysfs, sysfs binary attributes, module init/exit infrastructure, and the generated `kernel/kheaders_data.tar.xz` build artifact.

## Integration Points
- Exposes `/sys/kernel/kheaders.tar.xz`.
- Integrates with build-system generation of the compressed header archive.
- Consumed by external observability tools that need matching kernel headers.

## Risks
- Build fails if `kernel/kheaders_data.tar.xz` is missing when this object is built.
- Runtime sysfs creation depends on `kernel_kobj` already existing.
- The embedded archive increases kernel/module size and must match the configured source/build headers.

## Test/Build Signals
- Build with the kheaders configuration enabled and confirm the `.incbin` artifact exists.
- Runtime signal is a readable `/sys/kernel/kheaders.tar.xz` with nonzero size.
- Module unload or cleanup should remove the sysfs binary attribute.
