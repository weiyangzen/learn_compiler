# Research: sources/linux/drivers/regulator/core.c

## Purpose

`core.c` implements the Linux regulator framework core: registration of regulator providers, lookup and lifetime management for consumers, constraint enforcement, voltage/current/mode operations, supply-chain resolution, coupling, notifications, sysfs/debugfs visibility, suspend/resume handling, and late cleanup of unused regulators. It is the central integration layer between regulator drivers exposing `struct regulator_desc` operations and consumers using APIs such as `regulator_get()`, `regulator_enable()`, `regulator_set_voltage()`, bulk helpers, notifier registration, and suspend configuration.

## Important APIs and Data Structures

- Global framework state includes `regulator_map_list`, `regulator_ena_gpio_list`, `regulator_supply_alias_list`, `regulator_coupler_list`, `regulator_list_mutex`, `regulator_nesting_mutex`, and the wait/wound class `regulator_ww_class`.
- Local mapping structures:
  - `struct regulator_map` binds a consumer device name and supply name to a `struct regulator_dev`.
  - `struct regulator_enable_gpio` tracks shared enable GPIO request and enable counts.
  - `struct regulator_supply_alias` rewrites consumer lookups to alternate device/supply pairs.
  - `struct regulator_event_work` defers forwarded supply events into process context.
- Provider-facing APIs include `regulator_register()`, `regulator_unregister()`, `rdev_get_drvdata()`, `rdev_get_id()`, `rdev_get_dev()`, `rdev_get_regmap()`, `regulator_notifier_call_chain()`, and `regulator_coupler_register()`.
- Consumer-facing APIs include `regulator_get()`, `regulator_get_exclusive()`, `regulator_get_optional()`, `regulator_put()`, enable/disable/force/deferred disable, voltage/current/mode/bypass/load/error APIs, notifier APIs, and bulk get/enable/disable/free helpers.
- Locking is centered on per-`regulator_dev` `ww_mutex` locks wrapped by `regulator_lock_nested()`, `regulator_lock_dependent()`, and recursive/coupled locking helpers. The core tracks `mutex_owner` and `ref_cnt` so one task can re-enter a regulator lock.
- `struct regulator_dev` fields used heavily here include `desc`, `constraints`, `regmap`, `supply`, `supply_name`, `consumer_list`, `use_count`, `open_count`, `exclusive`, `ena_pin`, `ena_gpio_state`, `coupling_desc`, `notifier`, `disable_work`, cached error flags, `constraints_pending`, and the auxiliary bus device `bdev`.

## Control Flow

- Registration starts in `regulator_register()`. It validates descriptor shape, duplicates the config, parses DT/platform init data, initializes the `regulator_dev`, copies constraints, optionally runs `init_cb`, claims enable GPIOs, applies machine constraints, initializes coupling, installs consumer supply mappings, creates the regulator class device, tries supply resolution, optionally creates a regulator bus device for later supply retry, initializes debugfs, and attempts coupling resolution.
- Constraint setup is handled by `set_machine_constraints()`, which enforces voltage/current ranges, input limits, suspend initial state, initial mode or DRMS load, ramp/pull-down/soft-start/protection/active-discharge constraints, and boot-on/always-on enable behavior. If a required supply is missing, it returns `-EPROBE_DEFER` and `regulator_register()` may mark `constraints_pending`.
- Supply lookup flows through `regulator_dev_lookup()`: aliases are applied, DT lookup is tried, board mappings are scanned, direct name lookup is attempted, and unresolved lookups return `-ENODEV`. `regulator_resolve_supply()` recursively resolves provider supplies, substitutes the dummy regulator under full constraints, prevents self-supply, checks parent binding, locks both child and supply, calls `set_supply()`, registers supply event forwarding, retries pending constraints, and creates debugfs links.
- Consumer acquisition uses `_regulator_get()`, which calls `regulator_dev_lookup()` and `_regulator_get_common()`. The common path handles dummy supplies, exclusive/open-count checks, unresolved coupling deferral, supply resolution, provider module references, consumer allocation via `create_regulator()`, debugfs/sysfs links, exclusive initial state mirroring, and device links.
- Enable and disable operations use dependent locking across the regulator and its supply/coupled graph. `_regulator_enable()` recursively enables supplies when needed, balances coupled voltages, updates per-consumer load accounting, enables hardware or GPIO on first use, and emits enable notifications. `_regulator_disable()` checks per-consumer enable balance, blocks disabling `always_on` regulators, emits pre/abort/final notifications, updates `use_count`, rebalances coupling, and recursively disables unused supplies.
- Voltage setting records each consumer's requested range, checks constraints, balances coupled regulators, maps voltage ranges to selectors, notifies pre/abort/final voltage changes, handles selector stepping, ramp delays, max step constraints, and parent supply voltage changes for dropout requirements.
- Current, mode, load, bypass, error, and power budget APIs mostly lock the target regulator, check constraints or operation masks, call descriptor operations, and update per-consumer/framework accounting.
- Notifications use `_notifier_call_chain()` for blocking notifier delivery and optional netlink events. `regulator_notifier_call_chain()` also calls `regulator_handle_critical()` before notifying consumers. Local supply event forwarding registers a notifier on a resolved supply and forwards under-voltage events through `regulator_event_work_fn()` on `system_highpri_wq`.
- Initialization registers the regulator bus, class, bus driver, debugfs root, dummy regulator, and generic coupler in `regulator_init()`. `regulator_init_complete()` marks DT systems as full-constraints and schedules delayed late cleanup; cleanup disables unused non-always-on regulators when constraints permit unless `regulator_ignore_unused` is set.

## Dependencies

- Regulator framework headers: `consumer.h`, `driver.h`, `machine.h`, `of_regulator.h`, `coupler.h`, plus local `dummy.h`, `internal.h`, and `regnl.h`.
- Kernel infrastructure: device model, bus/class registration, sysfs, debugfs, device links, workqueues, async domain, notifier chains, mutexes and ww-mutexes, GPIO descriptors, regmap, module references, OF/DT helpers, suspend PM state, reboot/hardware protection hooks, tracepoints, and optional regulator netlink events.
- Provider drivers depend on this file's exported registration and helper APIs; consumer drivers depend on the exported regulator handle APIs.

## Integration Points

- Regulator drivers register descriptors through `regulator_register()`/`devm_regulator_register()` and provide `struct regulator_ops` callbacks. The CPCAP, ChromeOS EC, DA903x, DA9052, and DA9055 drivers in this work item are direct clients of this core.
- Device tree and platform data enter through regulator init data parsing, `of_regulator_dev_lookup()`, `regulator_of_get_init_data()`, supply names, `regulators` child nodes, GPIO descriptors, and consumer supply maps.
- The regulator bus exists to retry unresolved supply relationships when other devices bind; its probe always attempts `regulator_resolve_supply()`.
- Sysfs class attributes and debugfs files expose voltage/current/state/mode/constraints/supply maps/summary to diagnostics.
- Notifier chains link regulator providers, consumers, critical shutdown policy, netlink event emission, and local supply event propagation.
- Coupling integrates with DT coupling metadata and `struct regulator_coupler` implementations; the generic coupler only supports always-on pairs.

## Risks

- Lock ordering is complex. Supply resolution, coupled balancing, debugfs summary, and nested operations rely on ww-mutex backoff and explicit unlock paths; small mistakes can deadlock or release the wrong reference.
- `regulator_resolve_supply()` owns several concurrent states: unresolved supply, pending constraints, supply handle creation, event forwarding registration, and rollback. The local forwarding addition introduces extra lifetime coupling between a child `rdev`, its supply notifier, queued work, and unregister paths.
- Reference accounting spans device refs, module refs, `open_count`, `use_count`, per-consumer `enable_count`, deferred disables, supply handles, and shared GPIO counts. Incorrect unwinding can leak providers, leave supplies on, or underflow enable counts.
- Constraint enforcement is safety-critical. Incorrect voltage/current range handling, dummy regulator substitution, full-constraints assumptions, or late cleanup can break hardware power sequencing.
- `regulator_event_work_fn()` forwards only selected events and uses a device reference to keep the child alive until the work completes; unregister paths must unregister the notifier before releasing supplies to avoid stale callbacks.
- Bulk enable runs asynchronously; provider callbacks and shared supplies must tolerate concurrent enable attempts under core locking.
- Late cleanup may disable regulators that firmware left on if constraints are considered complete and no consumers are present.

## Test and Build Signals

- Build coverage should include `CONFIG_REGULATOR`, `CONFIG_OF`, `CONFIG_DEBUG_FS`, `CONFIG_PM`/`CONFIG_SUSPEND`, GPIO support, regmap support, and optional `CONFIG_REGULATOR_NETLINK_EVENTS`.
- Static build signals include successful compilation of exported symbols used by regulator providers and consumers, no unresolved local helpers (`kmalloc_obj`, `kzalloc_obj`, `kzalloc_objs` are expected local/kernel allocation wrappers/macros), and no lockdep annotation failures.
- Runtime signals include provider registration success, correct `-EPROBE_DEFER` behavior for missing supplies, sysfs/debugfs regulator entries, regulator summary tree correctness, balanced enable/disable counts, expected notifier delivery, and late cleanup logs.
- Regression tests should stress supply chains, dummy supplies under full constraints, boot-on/always-on supplies, shared enable GPIOs, coupled voltage balancing, deferred disable work, exclusive get, bulk enable unwind, suspend/resume states, and under-voltage forwarding from a supply to a downstream regulator.
