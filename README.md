# Rust Learnings

Small Rust programs I wrote while learning the language, one folder per exercise.

| Folder | Program | What it practises |
| --- | --- | --- |
| `week-1-t-1` | Fibonacci sequence generator | User input, parsing and functions |
| `week-1-t-2` | Tuple exercises | Tuples, destructuring and `match` |
| `week-2` | Wallet system | Structs, traits and `Result` errors |
| `week-3` | Order book for buy and sell orders | Enums, vectors and `Option` |

The wallets and orders are simulated in memory. Nothing connects to a real blockchain or market.

## Run an exercise

You need [Rust](https://www.rust-lang.org/tools/install) 1.85 or newer, because the projects use the 2024 edition.

```bash
git clone https://github.com/thedirtyastro/rust-learnings.git
cd rust-learnings/week-2
cargo run
```

Each folder is its own Cargo project, so change into the one you want before running it.
