# Research: sources/libabigail/tests/data/test-diff-suppr/test30-priv-lib-v1.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test30-priv-lib-v1.cc`
Private-library implementation variant. It defines an unrelated `opaque_class` plus `private_function(opaque_class*)`; despite including `test30-priv-lib-v1.h`, the exported private function uses a different local class. Study note: this intentionally complicates private/public suppression by mixing similarly named but distinct internal class roles.
