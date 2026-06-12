# Research: sources/linux/tools/mm/slabinfo-gnuplot.sh

## Purpose
`slabinfo-gnuplot.sh` preprocesses repeated `slabinfo -X` samples and generates PNG graphs for total memory/loss or top slab size/loss data. It is a visualization helper for slab behavior over time.

## Important APIs/Data Structures
Global settings include `xmin`, `xmax`, `width`, `height`, `mode`, and arrays `files`/`t_files`. Functions include `do_preprocess()`, `do_slabs_plotting()`, `do_totals_plotting()`, `parse_opts()`, and `parse_args()`.

## Control Flow
Option parsing selects preprocessing, totals plotting, or slab plotting, plus sample range and image size. Preprocess mode extracts "Slabs sorted by loss", "Slabs sorted by size", and "Memory used" records with `grep`/`awk`, writes derived data files, then calls gnuplot. Plot modes feed existing derived files into inline gnuplot scripts to create PNG outputs.

## Dependencies
It depends on bash, `grep`, `awk`, `wc`, `basename`, and `gnuplot`. Input files must contain `slabinfo -X` output sections with stable headings and column positions.

## Integration Points
This script consumes output from `slabinfo.c` extended totals mode and produces image artifacts for performance or memory-analysis reports. It can overlay totals from multiple files with `-t`.

## Risks
Parsing relies on human-readable table headings and columns, so `slabinfo -X` format changes can break extraction. The script writes derived files and PNGs in the current directory using `basename`, which can collide across inputs with the same basename.

## Test/Build Signals
A successful run prints generated PNG filenames. Smoke validation is collecting a short `slabinfo -X` sample file, running `./slabinfo-gnuplot.sh sample`, and checking for `sample-totals.png` and slab graph PNGs.
