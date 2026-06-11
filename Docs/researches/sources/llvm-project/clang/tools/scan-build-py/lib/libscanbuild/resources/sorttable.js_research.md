# Research: sources/llvm-project/clang/tools/scan-build-py/lib/libscanbuild/resources/sorttable.js

Source group: `group-006103-8b82071a654b`
Grouped report: `Docs/researches/groups/group-006103-8b82071a654b_research.md`

## `sources/llvm-project/clang/tools/scan-build-py/lib/libscanbuild/resources/sorttable.js`
Vendored generic table sorter used by generated HTML reports. It exposes `sorttable.init/makeSortable/guessType/getInnerText` plus browser-compat event helpers and a stable `shaker_sort`. Integration role is client-side sorting of report tables built by `report.py`. Risks: legacy global-variable style, browser-sniffing, and old IE/Safari compatibility paths make it fragile to maintenance; the numeric regex includes odd currency glyphs, indicating historical encoding drift.
