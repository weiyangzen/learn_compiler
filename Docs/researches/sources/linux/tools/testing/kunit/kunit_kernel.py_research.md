# Research: sources/linux/tools/testing/kunit/kunit_kernel.py

## Purpose
Owns kernel source-tree operations for KUnit: creating `.config`, building the kernel, launching UML or QEMU, teeing kernel output, enforcing timeouts, and cleaning terminal state.

## Important APIs/data structures
Defines path constants, `ConfigError`, `BuildError`, operation classes `LinuxSourceTreeOperations`, `LinuxSourceTreeOperationsQemu`, `LinuxSourceTreeOperationsUml`, and main facade `LinuxSourceTree`. Helper functions include `get_kconfig_path()`, `get_kunitconfig_path()`, `get_parsed_kunitconfig()`, `_default_qemu_config_path()`, `_get_qemu_ops()`, and `get_outfile_path()`.

## Control flow
`LinuxSourceTree.__init__()` selects UML or dynamically imports a QEMU config, loads and merges Kconfig fragments, and installs a SIGINT handler. `build_reconfig()` decides whether `.config` can be reused or must be regenerated; `build_kernel()` runs olddefconfig and make; `run_kernel()` builds KUnit command-line parameters, starts UML/QEMU, streams stdout to `test.log`, yields lines to the parser, and terminates on timeout.

## Dependencies
Depends on `subprocess`, `importlib`, `signal`, `threading`, `shutil`, `kunit_config`, `qemu_config`, make, QEMU binaries, UML kernels, and Linux build artifacts.

## Integration points
Created by `kunit.py` via `tree_from_args()`. Imports files under `qemu_configs/`, writes `.kunitconfig`, `.config`, `last_used_kunitconfig`, and `test.log` inside the build directory, and supplies output streams to `kunit_parser`.

## Risks
Dynamic import mutates `extra_qemu_params` in the frozen dataclass by extending the list, so repeated use can accumulate CLI args if the same module object is reused. Timeout handling runs in a background thread and only terminates the process after wait exceptions. Kconfig validation can fail when dependencies are unmet, especially on UML. QEMU command always includes KVM, HVF, and TCG accelerator fallbacks, which may produce host-specific behavior.

## Test/build signals
`LinuxSourceTreeTest` covers invalid configs, multiple fragments, arch validation, config regeneration, output teeing, argument non-mutation, and terminal reset behavior. End-to-end signal is `kunit.py run` creating a valid config, building, writing `test.log`, and returning parsed KTAP.
