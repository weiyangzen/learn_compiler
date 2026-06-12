# Research: sources/linux/tools/Makefile

## Purpose
This top-level tools Makefile routes `make -C tools <target>` to individual Linux userspace tool subdirectories and provides aggregate build/install/clean targets.

## Important APIs/Data Structures
Targets include `help`, individual tools such as `acpi`, `cpupower`, `perf`, `selftests`, `thermal`, `freefall`, `kvm_stat`, and `ynl`, aggregate `all`, aggregate `install`, and aggregate `clean`. It includes `scripts/Makefile.include` and uses recursive `$(MAKE) -C` calls with per-target variables such as `DESTDIR`.

## Control Flow
Invoking a named tool target descends into that tool directory. `all` depends on a broad tool list. Install targets build or install selected tools into the requested destination. Clean targets recurse into subdirectories and remove build outputs. `FORCE` makes recursive targets always run.

## Dependencies
It depends on the tools directory layout, subdirectory Makefiles, common scripts under `tools/scripts`, and each tool's own compiler/library dependencies.

## Integration Points
The accounting Makefile under `tools/accounting` is not wired into the visible aggregate `all` target here, but follows the same standalone subdirectory pattern. Architecture headers under `tools/arch` support tools such as perf and selftests.

## Risks
Recursive make targets can fail because of missing optional host libraries. Aggregate targets may be broader than a developer expects and build many unrelated tools. Target lists must stay synchronized with actual subdirectories.

## Test/Build Signals
Signals are successful `make -C sources/linux/tools help`, targeted recursive builds, and clean/install target completion. Failures usually point at a subtool's dependencies rather than this dispatcher.
