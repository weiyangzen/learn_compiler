# Research: sources/libabigail/tests/data/test-symtab/basic/single_undefined_function.c

Source group: `group-004746-bc70807ee8e2`
Grouped report: `Docs/researches/groups/group-004746-bc70807ee8e2_research.md`

## `sources/libabigail/tests/data/test-symtab/basic/single_undefined_function.c`
Declares an external function and calls it from a `static` helper. The object should contribute an undefined function reference without exporting user symbols. Good for testing import-only function handling and filtering of static locals.
