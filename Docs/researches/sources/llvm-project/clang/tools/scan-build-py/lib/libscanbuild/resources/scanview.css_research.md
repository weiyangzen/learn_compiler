# Research: sources/llvm-project/clang/tools/scan-build-py/lib/libscanbuild/resources/scanview.css

Source group: `group-006103-8b82071a654b`
Grouped report: `Docs/researches/groups/group-006103-8b82071a654b_research.md`

## `sources/llvm-project/clang/tools/scan-build-py/lib/libscanbuild/resources/scanview.css`
Static stylesheet for generated HTML reports. It defines table-heavy legacy presentation (`SUMM_DESC`, `DESC`, `Q`, form table classes) and is copied verbatim into analyzer output directories by `report.copy_resource_files`. Integration role is purely UI, but it is build/package relevant because report generation assumes these assets exist beside `index.html`. Risk is duplication drift with the older Perl `scan-build` asset copies elsewhere in the tree.
