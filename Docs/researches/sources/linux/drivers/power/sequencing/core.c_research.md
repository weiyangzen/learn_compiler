# Research: sources/linux/drivers/power/sequencing/core.c

## Purpose
Implements the Linux power sequencing framework, allowing providers to register named targets made of dependency-ordered units and consumers to acquire descriptors and power targets on or off with shared reference counts.

## Important APIs/Data Structures
Core private data structures are `struct pwrseq_unit`, `struct pwrseq_unit_dep`, `struct pwrseq_target`, `struct pwrseq_device`, `struct pwrseq_desc`, and `struct pwrseq_match_data`. Exported APIs are `pwrseq_device_register`, `pwrseq_device_unregister`, `devm_pwrseq_device_register`, `pwrseq_device_get_drvdata`, `pwrseq_get`, `pwrseq_put`, `devm_pwrseq_get`, `pwrseq_power_on`, and `pwrseq_power_off`.

## Control Flow
Provider registration validates config, allocates a pwrseq bus device, builds target/unit graphs, rejects circular unit dependencies with a radix-tree visited set, and adds the device under a global read/write semaphore. Consumer lookup iterates pwrseq bus devices, calls provider `match`, selects the named target, pins the provider module, and returns a descriptor. Power-on recursively enables dependencies, reference-counts shared units, runs the target post-enable callback after releasing the state mutex, and rolls back on failure. Power-off disables the target and dependencies in reverse order when the last user releases them.

## Dependencies
Depends on Linux device/bus APIs, IDA, krefs, lists, rwsems, mutexes, radix trees, module ownership, devres, property/fwnode propagation, debugfs/seq_file when enabled, and provider/consumer pwrseq headers.

## Integration Points
Providers in this directory register `struct pwrseq_config` objects through the exported provider API. Consumers elsewhere call `pwrseq_get`/`devm_pwrseq_get` for target names such as `wlan`, `bluetooth`, `pcie`, or `uart`. Debugfs exposes current targets, units, dependencies, and enable counts via `/sys/kernel/debug/pwrseq` when debugfs is enabled.

## Risks
Dependency setup and rollback are subtle: circular graphs must be rejected, shared units must maintain balanced enable counts, and failed disable rolls dependencies back on. `pwrseq_power_on` runs `post_enable` outside the state lock, which improves concurrency but requires rollback if the delay/callback fails. Provider removal warns on active users and uses locks to avoid unregistering while descriptors are operating.

## Test/Build Signals
Build with `CONFIG_POWER_SEQUENCING`, plus `CONFIG_DEBUG_FS` to cover debug output. Tests should register synthetic providers with shared and nested dependencies, circular dependencies, target lookup failures, module pin failures, concurrent consumers, post-enable failure rollback, unregister with active users, and debugfs listing.
