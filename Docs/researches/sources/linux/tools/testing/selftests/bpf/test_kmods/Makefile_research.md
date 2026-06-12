# Research: sources/linux/tools/testing/selftests/bpf/test_kmods/Makefile

## Purpose
This Makefile builds BPF selftest kernel modules against a kernel build tree. It provides a compact kbuild wrapper for modules under `test_kmods/`.

## Important APIs/Data Structures
`TEST_KMOD_DIR` resolves the directory of the Makefile. `KDIR` defaults to the kernel root relative to that directory. `Q` is selected from `V=1` for quiet or verbose builds. Module objects are listed with kbuild `obj-m` assignments, and `CFLAGS_bpf_testmod.o` adds the local directory include path.

## Control Flow
The default build target delegates to the top-level kernel Makefile with `make -C $(KDIR) M=$(TEST_KMOD_DIR)`. Clean delegates similarly. kbuild handles compiling each listed module object into `.ko` files.

## Dependencies
It depends on GNU make, kernel kbuild, a configured kernel tree at `KDIR`, and compiler support matching the target kernel.

## Integration Points
It integrates user-space BPF selftests with kernel module compilation. The generated `.ko` files are consumed by scripts such as `test_kmod.sh` and module-specific test harnesses.

## Risks
The relative `KDIR` default assumes the kernel source layout is unchanged. Build failures may arise from missing generated kernel headers, incompatible compiler configuration, or absent architecture support for some test modules.

## Test/Build Signals
Successful `make` produces the module artifacts without errors. `make clean` should remove module build outputs through kbuild.
