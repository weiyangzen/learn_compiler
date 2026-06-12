# Research: sources/linux/drivers/char/misc_minor_kunit.c

## Purpose
KUnit coverage for misc-device registration behavior. The file focuses on minor allocation rules, duplicate handling, registration failure cleanup, and the ability to open misc nodes after registration.

## Important APIs/Data Structures
- `dev_static_minor` and `dev_misc_dynamic_minor`: baseline fixtures for fixed and dynamic minor registration.
- `struct miscdev_test_case`: parameter payload for static-minor range tests.
- `miscdev_find_minors()`: suite initializer that discovers currently available fixed minors in both static ranges so tests avoid environmental collisions.
- `miscdev_test_can_open()`: creates a temporary device node with `init_mknod()`, opens it with `filp_open()`, then removes it.
- Two KUnit suites:
  - `test_suite` (`kunit_test_suite`): ordinary runtime tests.
  - `test_init_suite` (`kunit_test_init_section_suite`): init-only coverage for scenarios meant to run earlier in boot.

## Control Flow
- Suite initialization first probes for free minors in low static and high static ranges and stores those values back into `miscdev_test_ranges`.
- Individual tests then exercise:
  - fixed-minor registration and reuse,
  - dynamic-minor allocation staying out of the static range,
  - duplicate minor and duplicate name failures,
  - cleanup after duplicate-name or mixed-range registration errors,
  - conflicts between static requests and already allocated dynamic minors,
  - re-registering a previously deregistered dynamic `miscdevice` without reinitializing the struct.
- Several tests also validate the node can actually be opened, not just registered.

## Dependencies
- Depends on KUnit, the misc core API from `misc.c`, VFS helpers (`filp_open`, `fput`), and init syscall helpers (`init_mknod`, `init_unlink`).
- Assumes access to the misc major and a writable test environment that can create temporary device nodes.

## Integration Points
- Validates the externally visible contract of `misc_register()` / `misc_deregister()`.
- Encodes assumptions that dynamic minors must stay above `MISC_DYNAMIC_MINOR` and that failed name collisions must not leak reserved minors.

## Risks
- Tests mutate real misc registrations and rely on discovered free minors; failures may depend on what else is built into the kernel image.
- `miscdev_test_can_open()` exercises actual device node creation, so environments lacking the expected init helpers would not be able to run it.
- Some checks lock in current allocator behavior, so intentional allocator redesigns would need matching test updates.

## Test/Build Signals
- This file itself is the main test/build signal for misc core behavior.
- Uses parameterized KUnit cases and init-section suites, which indicates coverage of both ordinary runtime paths and initialization-time assumptions.
- Build presence implies the kernel is configured with KUnit support for misc-device internals.
