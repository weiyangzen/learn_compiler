# Research: sources/linux/drivers/scsi/scsi_proto_test.c

## Purpose

`scsi_proto_test.c` is a KUnit test for selected packed structures and bitfields defined by `<scsi/scsi_proto.h>`. It verifies that byte-level SCSI protocol layouts decode into the expected fields on the build target.

## Important APIs/data structures

- `test_scsi_proto(struct kunit *test)`: single test case.
- `struct scsi_io_group_descriptor`: checked through a union overlay against a seven-byte array.
- `struct scsi_stream_status`: checked for permanent flag, stream identifier, and relative lifetime.
- `struct scsi_stream_status_header`: checked for big-endian length and number of open streams.
- KUnit structures: `scsi_proto_test_cases` and `scsi_proto_test_suite`.

## Control flow

The KUnit runner invokes `test_scsi_proto`. Each static union initializes raw bytes and then asserts expected decoded fields with `KUNIT_EXPECT_EQ()`. Multi-byte fields are read with `get_unaligned_be16()` or `get_unaligned_be32()` so the test checks protocol endian layout rather than native integer alignment assumptions.

## Dependencies

The file depends on KUnit, unaligned big-endian helpers, and `<scsi/scsi_proto.h>`. It does not include or depend on the rest of the SCSI implementation files in this group.

## Integration points

The test protects consumers of SCSI protocol headers, including scan, device, and command paths that rely on protocol-defined byte layouts. It is registered through `kunit_test_suite(scsi_proto_test_suite)` and carries module metadata for description, author, and GPL license.

## Risks

The test is narrow and only validates a few structure layouts. It will catch compiler, endian, or packing regressions for the covered fields but does not validate command behavior. Since it overlays raw arrays with structs, failures usually indicate a protocol header layout issue rather than a runtime bug in this file.

## Test/build signals

The expected signal is a KUnit suite named `scsi_proto` with one passing case. Build requires KUnit support. A failure in any expectation points to changed bitfield ordering, structure packing, or endian access behavior in `<scsi/scsi_proto.h>`.
