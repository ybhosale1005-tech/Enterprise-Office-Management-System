import express from "express";
import mongoose from "mongoose";
import cors from "cors";
import dotenv from "dotenv";
import authRoutes from"./modules/auth/auth.routes.js";
import taskRoutes from"./modules/task.routes.js";
dotenv.config();
const app=express();
app.use(cors());
app.use(express.json());
app.use("/api/auth",authRoutes);
app.use("/api/tasks",taskRoutes);
mongoose.connect(process.env.MONGO_URI)
.then(()=> console.log("DB Connected"))
.catch(err=> console.log(err));
app.listen(5000,()=> console.log("Server running"));
app serevr running 
import console.log("DB Conneceted")
import dotevn from express.json();
const mongoose= require("mongoose");
mongoose.connect("mongodb:)
catch(err=>console.log(err); 
.then(()=>console.log("DB Connected"))
dotenv.config();
import taskRoutes from"./express
mongoose express from express 
const app=express();
app.use(cors());
app.listen(5000,()=> console.log("DB Connected));
app.use import express from express
import cors from cors 
import authRouthes from modules task.routes.js
const app=express();
import authRoutes from"./modules/auth
dotenv.config connect 