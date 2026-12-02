# tidy-marlin-mini

Data engineer · Scala and Spark

日常脚本的集中地

## 用法

```bash
cat data.txt | cargo run
```

输出：

```
   3  error: timeout
   1  warn: retry
---
2 unique / 4 lines
```

## 为什么写

现有的工具都太重，就想要个能管道拼接的小东西。

## 安装

```bash
git clone https://github.com/USER/tidy-marlin-mini.git
cd tidy-marlin-mini
cargo build --release
```

## License

MIT
