# Research: sources/llvm-project/libcxx/utils/visualize-historical

## Purpose
Builds an interactive Plotly HTML chart from historical LNT metric files named by commit, ordered by Git history.

## Important APIs/Data Structures
`Commit` wraps a Git repository and SHA with cached `show`, `shortrev`, `fullrev`, and `commit_date` properties plus ancestor ordering. `parse_lnt` aggregates repeated benchmark metrics. `create_plot` constructs the Plotly scatter chart.

## Control Flow
The CLI loads all `*.lnt` files, parses each into benchmark rows, wraps file stems as commits, prefetches Git metadata, computes rev-list order, creates a Pandas DataFrame, optionally filters benchmarks by regex, then writes an HTML plot and optionally opens it.

## Dependencies
Uses standard Python modules plus `GitPython`, `pandas`, `plotly`, and `tqdm`; trendline options can require `statsmodels`.

## Integration Points
Consumes LNT output produced by benchmark parsers and historical benchmark runs. Git metadata is used for chronological ordering and hover text.

## Risks
`parse_lnt` splits identifiers on a single dot, so benchmark names must already be dot-free. `Commit.__lt__` uses `git -C <git_dir>`, which may not be the worktree path expected by all Git commands.

## Test/Build Signals
Success produces an HTML file with one data series per benchmark. Empty filters and malformed LNT lines raise errors.
