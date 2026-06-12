# Research: sources/linux/arch/xtensa/platforms/iss/simdisk.c

**Purpose**
Implements a simple block device whose backing storage is a host file reached through ISS simulator syscalls.

**Important APIs/Data Structures**
- `struct simdisk` state with backing filename, gendisk, proc entry, size, fd, and user count.
- Block hooks `simdisk_submit_bio()`, `simdisk_open()`, `simdisk_release()`.
- Attachment management `simdisk_attach()` / `simdisk_detach()`.
- Procfs control surface `proc_read_simdisk()` / `proc_write_simdisk()`.

**Control Flow**
Module/boot init registers a block major, allocates one or more `simdisk` instances, creates `/proc/simdisk/*` control files, and optionally attaches configured host filenames. BIO submission maps each segment, seeks and reads/writes the host file, then completes the BIO. Proc writes detach or reattach the backing file dynamically, while teardown removes disks, proc entries, and the major registration.

**Dependencies**
- Linux block layer, bio helpers, procfs, module params, and ISS `simcall` wrappers.

**Integration Points**
- Optional ISS platform feature built under `CONFIG_BLK_DEV_SIMDISK`.
- Uses simulator host file descriptors as the “device” implementation.

**Risks**
- Host-file backed block semantics are only as reliable as the simulator I/O API; short writes or host errors are surfaced late.
- Dynamic detach/attach via procfs must coordinate with open-user counts to avoid use-after-close behavior.
- The major number is fixed by default, which can conflict in unusual setups.

**Test/Build Signals**
- Build signal: module parameters and proc entries only exist when the object is built.
- Runtime signal: logs major registration, attach/detach events, and host I/O errors.
