# Research: sources/gcc/libstdc++-v3/testsuite/util/common_type/priority_queue/detail/ds_string_form.hpp

## Purpose
This header formats PBDS priority-queue container categories into stable short names and XML descriptions.

## Important APIs/Data Structures
- `ds_string_form<Cntnr, Tag>` specializations for `pairing_heap_tag`, `thin_heap_tag`, `binomial_heap_tag`, `rc_binomial_heap_tag`, `binary_heap_tag`, and `sequence_tag`.
- Each specialization exposes static `name()` and `desc()`.

## Control Flow
- Compile-time tag dispatch selects the correct specialization and returns fixed strings for each heap family.

## Dependencies
- Includes `<string>`, `<ext/pb_ds/tag_and_trait.hpp>`, and `<io/xml.hpp>`.

## Integration Points
- Consumed by `common_type/priority_queue/string_form.hpp`.
- Feeds benchmark/report naming for PBDS priority queues.

## Risks
- New heap tags require explicit specialization.
- The names are intentionally concise, so any rename propagates to all result consumers.

## Test/Build Signals
- No standalone tests.
- Issues appear in formatting output or template instantiation failures.
