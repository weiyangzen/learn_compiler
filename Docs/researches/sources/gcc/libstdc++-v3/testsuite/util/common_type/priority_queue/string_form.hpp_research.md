# Research: sources/gcc/libstdc++-v3/testsuite/util/common_type/priority_queue/string_form.hpp

## Purpose
This is the top-level string formatter for PBDS and native priority-queue containers.

## Important APIs/Data Structures
- `detail::pb_ds_string_form<Cntnr>` delegates to `detail::ds_string_form<Cntnr, typename Cntnr::container_category>`.
- `detail::native_string_form<Cntnr>` delegates to the native adapter's `name()` and `desc()`.
- `detail::tag_select_string_form<Cntnr, Tag>` routes native priority queues tagged with `native_pq_tag` to native formatting.
- Public `string_form<Cntnr>` exposes the selected implementation.

## Control Flow
- Compile-time tag dispatch distinguishes PBDS heaps from the native `std::priority_queue` wrapper.
- `name()` and `desc()` are simple forwarding functions.

## Dependencies
- Includes PBDS type utilities, `native_type/native_priority_queue.hpp`, the detailed PQ formatter, and `<io/xml.hpp>`.

## Integration Points
- Used by priority-queue performance tests when emitting result metadata.

## Risks
- Assumes every formatted container defines `container_category`.
- Native-vs-PBDS selection is tag-based, so mis-tagged wrappers will be mislabeled.

## Test/Build Signals
- No direct runtime tests.
- Formatting failures surface in benchmark XML or compile-time instantiation errors.
