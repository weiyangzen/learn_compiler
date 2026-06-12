# Research: sources/linux/security/apparmor/policy_unpack_test.c

## Purpose
`policy_unpack_test.c` provides KUnit tests for AppArmor policy unpacking primitives. It verifies bounds checks, control-code matching, named element parsing, arrays, blobs, strings, duplicated strings, and integer readers used by the production parser.

## Important APIs/Data Structures
- `policy_unpack_test_init()` allocates a test buffer and initializes a `struct aa_ext`.
- Helpers such as `alloc_test_buffer()`, `free_test_buffer()`, `setup_aa_ext()`, and pack helpers write serialized values into the test buffer.
- Test cases call KUnit-visible functions exported from `policy_unpack.c`: `aa_inbounds()`, `aa_unpack_array()`, `aa_unpack_blob()`, `aa_unpack_str()`, `aa_unpack_strdup()`, `aa_unpack_nameX()`, `aa_unpack_u16_chunk()`, `aa_unpack_u32()`, `aa_unpack_u64()`, and `aa_unpack_X()`.
- The file declares `MODULE_IMPORT_NS("EXPORTED_FOR_KUNIT_TESTING")` for access to test-only exports.

## Control Flow
Each test prepares a serialized byte stream, resets `e->pos`, calls one unpack helper, and asserts return values, decoded data, and cursor movement. Failure cases intentionally truncate buffers, use wrong codes, or wrong names to ensure helpers return failure and leave the read head at the expected location.

The KUnit suite table collects all test functions and registers them as a module-described AppArmor unpack test suite.

## Dependencies
- KUnit framework and `kunit/visibility.h`.
- AppArmor policy and policy unpack headers.
- Little-endian unaligned encoding helpers used to construct test inputs.

## Integration Points
- Directly validates parser primitives used by `policy_unpack.c`.
- Build integration depends on the AppArmor KUnit configuration and the test-only export namespace.
- Failures indicate risk in all higher-level AppArmor binary policy loading.

## Risks
- Tests focus on primitive unpackers, not complete profile parsing or compatibility mapping.
- The test buffer writer must mirror the serialized ABI accurately; a stale helper could mask production parser bugs.
- Cursor reset behavior is important because many production fields are optional and rely on non-consuming failures.

## Test/Build Signals
- Running the KUnit suite should report all AppArmor policy unpack primitive tests passing.
- Important signals are failures in out-of-bounds tests, wrong-name or wrong-code tests, and string null-termination expectations.
- Build should include KUnit and AppArmor test exports; module metadata identifies the suite as "KUnit tests for AppArmor's policy unpack".
